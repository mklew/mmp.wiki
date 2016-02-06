Multi partition paxos
================================

Correct usage:
* all _transactional_ statements **must** succeed or **must** be retried prior to committing transaction - otherwise consistency will be broken. More about it here: <https://cassandra-transactions.myjetbrains.com/youtrack/issue/MPP-15#comment=95-34>

This is work in progress and following notes are just my ideas of implementation. Code is under development.
===============

How implementation works
================================

Definitions:
* Paxos cohort / paxos group - replicas of particular token from token ring


Laws:
---------
* transaction can only proceed with its own proposal if its paxos instance can be uniquely identified across quorum of paxos cohort
* transaction cannot create pointer to paxos round if that would result in it belonging to more than 1 paxos round, it that is the case then it has to add itself to "awaiting"


What does it mean "logical single paxos instance"?
Paxos instance (round) is identified by algorithm which takes into account transaction items and conflict resolution with other transactions.
If for transaction at given node there is only one candidate then it can proceed to propose itself.
If there is single transaction round at least for quorum of paxos cohort (that would mean that others do not have quorum), then it can enter "prepare stage".

Once this single logical transaction round is reached there is no way for other transactions to create another paxos round which would break this singularity. However other transaction, that participate in same logical single round can try to execute. Paxos will guarantee that only one will succeed. Commit in Mp will roll back other transactions, where roll back means deleting their private memtables.


Notes:
----------
* paxos within node is identified by UUID (transaction's timeuuid which begun paxos round can be used)
* paxos round has no global identification. It is logically identified by TransactionState. TransactionStates that conflict converge into single logical paxos round.
* transaction items are sorted by keyspace/cf/token
* transactions are sorted by timestamp from their transaction ID
* sorting order of transaction items is important for acquiring lock per transaction item to update index and create "pointers" to MppPaxosState
* sorting order of transaction's is important in order to uniquely identify paxos instance.

Mpp Paxos algorithm's stages:

1. Preprepare
Stay on this stage until condition is satisfied or transaction is rolledback.

Condition: For each Paxos cohort, paxos instance is uniquely identified.

If condition is not met in some cohorts: proceed with conflicting transactions (that will either result in rollback of this transaction or will result in unique paxos instance) 

2. Prepare
Send prepare to each paxos cohort, upon quorum from each cohort move on to propose

3. Propose
For each paxos cohort, propose transaction state, upon quorum of acceptances from each cohort move on to commit

4. Commit
Send commit to all participating nodes


How to find Paxos instance for given transaction? 
--------
 there can be many concurrently running candidates for that transaction

1. Acquire lock per transaction item of given transaction state - locks are acquired using sorted transaction items so that there are no deadlocks
2. Query MppPaxosIndex by each transaction item
3. There can be 0, 1 or MppPaxosRoundPointers
4. In case of 0, create new MppPaxosRoundPointers with MppPaxosRoundPointer pointing to newly created MppPaxosState and add info about this round for each transaction item 
4. If conflicts have been already resolved, check if this transaction exists in one of the pointers (added by third transaction) if not then create pointer on its own and remove itself from "awaitingCandidates"
5. In other case add itself as "candidate to be checked" to each conflicting MppPaxosRoundPointer
5. If for some items there is no MppPaxosRoundPointers but there are conflicts for other TxItems then for those missing create MppPaxosRoundPointers and add itself to "awaitingCandidates" that can be acquired by other transaction - this will allow other transaction to come in, resolve conflict, start new paxos instance and maybe add this candidate as conflicting into its MppPaxosRoundPointer
6. For each possible conflicting transaction check using conflict_checking algorithm if there is conflict or not
7. If there are no real conflicts try this procedure once again, passing information about "resolved conflicts" so that they won't be checked again
8. If there are conflicts acquire locks per transaction item
9. For each conflict add itself to conflictingTransactions list

Reading with MP Paxos
----------------------
1. Select for some key in some column family
2. TransactionItem can be created for this keyspace, column family, token(key)
3. Replicas can be found.
4. Their MpPaxosIndex can be checked to see if there are any MpPaxosPointers for that transaction item
5. If there are then try to finish that paxos round, which requires checking everything again -- given transaction state check if there is unique paxos instance across all nodes.
6. When paxos round is finished (rollbacked or committed) then just do read.

Notes:
* in MppPaxosPointer TransactionState has to be kept because this is starting point to do MP Paxos


Conflict checking notes
---------------------
* data may not be consistent on single node -> need to read from quorum to get consistent data
* if data is read then private transaction data can be marked as "frozen" and consistent data put into it.
* conflict can be checked on the cell level
* conflict checking can be simpler, quicker because it is just tradeoff between performance and concurrency. 
* still quorum read of data has to be done, but it would have to be done anyway during committing paxos round so it just happens earlier.
