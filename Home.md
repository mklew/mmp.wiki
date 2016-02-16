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


Laws, rules:
---------
* transaction can only proceed with its own proposal if its paxos instance can be uniquely identified across quorum of paxos cohort
* transaction cannot participate in paxos round if:
  * it has unresolved potential conflicts with other participants - it must check whether there IS or there IS NOT conflict
  * there are more than 1 paxos rounds being played among all conflicting participants - in other words - participant can join paxos round only if it has single option to choose
* new participant is supposed to resolve all conflicts across all tokens with ALL PREVIOUS participants.
* new participant is always appended at the end of participants list
* participant holds references to other participants that have to be rolled back in case that participant commits - these references are bidrectional



What does it mean "logical single paxos instance"?
Paxos instance (round) is identified by algorithm which takes into account transaction items and conflict resolution with other participants (transactions).

If there is single transaction round at least for quorum of paxos cohort (that would mean that others do not have quorum), then it can enter "prepare stage".

Once this single logical transaction round is reached there is no way for other transactions to create another paxos round which would break this singularity. However other transaction, that participate in same logical single round can try to execute. Paxos will guarantee that only one will succeed. Commit in Mp will roll back other transactions, where roll back means deleting their private memtables.


Notes:
----------
* paxos within node is identified by new, random UUID 
* paxos round has no global identification. It is logically identified by TransactionState. TransactionStates that conflict converge into single logical paxos round.
* transaction items are sorted by keyspace/cf/token
* sorting order of transaction items is important for acquiring lock per transaction item to update index and create "pointers" to MppPaxosState

Mpp Paxos algorithm's stages:

1. Preprepare
Stay on this stage until condition is satisfied or transaction is rolledback.

Condition: For each Paxos cohort, paxos instance is uniquely identified.

If condition is not met in some cohorts: proceed with conflicting transactions (that will either result in rollback of this transaction or will result in unique paxos instance) - THIS IS NOT CLEAR AT THE MOMENT

2. Prepare
Send prepare to each paxos cohort, upon quorum from each cohort move on to propose

3. Propose
For each paxos cohort, propose transaction state, upon quorum of acceptances from each cohort move on to commit

4. Commit
Send commit to all participating nodes


How to register transaction in MpIndex? 
--------
Given TransactionState: ts at Node: node

1. Filter ts items by those owned by node
2. Acquire locks for those _sorted items_ - guarantee of no deadlock
3. Create new _participant_ p
4. Register _p_ for each item
5. If there are no other participants then start a round. Exit releasing nodes. Proceed with next phase
6. If there are other participants then check for conflict with all of them across all items
7. Record all resolutions
8. If all conflicts were resolved check if all conflicting participants participate in same paxos round. If yes, then join that round and proceed. Else: this transaction is blocked and cannot proceed. Might retry to join round if other participant that is blocking it rolls back.

Reading with MP Paxos
----------------------
Idea 1: longer execution path

1. Select for some key in some column family
2. TransactionItem can be created for this keyspace, column family, token(key)
3. Replicas can be found.
4. Acquire that item at mp index
5. Find participants for that item
6. See if they conflict: if select is for whole partition then they must conflict. If select is for partition and clustering key then there is chance that there is no conflict.
7. Return all conflicting TransactionStates
8. Filter transaction states by those that were returned by quorum
9. Try to execute one of them. 
10. After success try again to "read with paxos" 
11. Eventually there are no more participants and consistent data is returned.

Idea 2: Shorter execution path

first points same as above: given item, find replicas, find participants

1. Find all paxos ids
2. For each paxos round
3. Do prepare
4. If there is in progress proposal of transaction state, try to proceed with proposal
5. (short circut: can check if this TX is really conflicting with item) If not then can continue with execution in the background, but do just read of data
6. If there are no proposals, just read data.

Notes:
* in MppPaxosParticipant TransactionState has to be kept because this is starting point to do MP Paxos


Conflict checking notes
---------------------
* data may not be consistent on single node -> need to read from quorum to get consistent data
* if data is read then private transaction data can be marked as "frozen" and consistent data put into it.
* conflict can be checked on the cell level
* conflict checking can be simpler, quicker because it is just tradeoff between performance and concurrency. 
* still quorum read of data has to be done, but it would have to be done anyway during committing paxos round so it just happens earlier.
