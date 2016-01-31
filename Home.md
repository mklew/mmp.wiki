Multi partition paxos
================================

Correct usage:
* all _transactional_ statements **must** succeed or **must** be retried prior to committing transaction - otherwise consistency will be broken. More about it here: <https://cassandra-transactions.myjetbrains.com/youtrack/issue/MPP-15#comment=95-34>

