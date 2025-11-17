*1st Sept, 2025*

In BDA, data becomes eventually consistent, not immediately. Perfect synchronization does not exist.
Architecture links:
https://learn.microsoft.com/en-us/azure/architecture/databases/guide/big-data-architectures

https://www.tutorialspoint.com/big_data_analytics/big_data_architecture.htm

#### Consensus in Distributed Systems

Consensus algorithms ensure that multiple nodes agree on a single, consistent value or decision even in the presence of failures or network delays.  They form the foundation of reliable distributed databases, coordination services, and fault-tolerant systems.

Without consensus algorithms, distributed systems would struggle to coordinate actions, leading to potential data corruption, service interruptions, and vulnerability to network partitions or component failures.

**Common Use Cases**
- Leader election
- Replicated state machines  
- Log replication

Two main consensus algorithms are:
1. **Paxos**
2. **Raft**

### Paxos Algorithm
- discovered by Lamport
- Used in systems like **Google Chubby, Zookeeper, Cassandra,** and **etcd** for coordination and consistency.
- ensures that multiple nodes agree on a single value, even if some nodes fail or messages are delayed
- it is crucial for achieving [reliability](https://www.geeksforgeeks.org/system-design/reliability-in-system-design/) and [consistency](https://www.geeksforgeeks.org/system-design/consistency-in-system-design/) in networks where components can unpredictably fail or become inaccessible
- Used in systems like Google Chubby, Zookeeper, Cassandra, and etcd for coordination and consistency.
Algo ensures:
1. safety ie only one value is chosen and all nodes will learn it
2. liveness, if majority nodes up and communicating, progress is made
*from geek for geeks*
- **Roles: (each node can play mult roles)
    - **Proposers: proposes a value
    - **Acceptors: Vote on proposed values and ensure a majority consensus.
    - **Learners: Learn the chosen value after consensus is reached.
- **Phases:
    - **Prepare Phase:
    - A proposer sends a prepare request with a unique proposal number to a majority of acceptors. Acceptors respond with a promise not to accept proposals with lower numbers and may include the last accepted proposal.
    - **Promise Phase:
    - If an acceptor receives a prepare request with a higher number than any previously seen, it promises not to accept any lower-numbered proposals.
    - **Accept Phase:
    - Upon receiving promises, the proposer sends an accept request with the proposal number and value to the acceptors. Acceptors accept the proposal if it matches their promise.
    - **Learn Phase:
    - Once a value is accepted by a majority, it is communicated to the learners as the chosen value.
	    - The value is either: 
	    - Its own proposed value, if no acceptor has accepted anything yet. 
	    - Otherwise, the value of the highest-numbered proposal returned by the Acceptors
	- Each Acceptor that receives Accept(n, value) accepts it, unless it has already promised to a higher-numbered proposal • Once a value is accepted by a majority, it is chosen. • Learners are informed of the chosen value.

**Quorum:** A majority of acceptors must agree on a proposal for it to be chosen, ensuring consistency.
**Fault** **Tolerance**: Paxos tolerates failures of some nodes, as long as a majority of acceptors remain operational, maintaining system reliability.



In a distributed setting, every activity among the nodes is tracked in a log. Kept in a txt file for simplicity. for eg instead of tables if we are to store db in mongodb, size reduces a lot.

### RAFT
- ensures that a cluster of servers agree on a single consistent log of operations, even with faliures
- used in kubernetes, etcd, consul, cockroachdb
- RethinkDB- for real-time 
- TiDB- TiDB is for ==organizations needing a highly scalable, cloud-native, MySQL-compatible distributed SQL database that can handle both transactional (OLTP) and analytical (OLAP) workloads together (HTAP)==
![](../attachments/Pasted%20image%2020250901121431.png)


RAFT begins by choosing a leader, all nodes are followers
- if a follower doesn't hear from a leader in a heartbeat -> it becomes a follower
- leader selected by majority 
- client query sent to leader
- leader appends query and data to log
- leader sends a RPC to all followers

Followers only vote for candidates with logs at least as complete as their own to prevent conflicts (so nodes doing same or similar tasks)
A committed log entry persists

Log grow large -> Log compaction needed
Raft uses snapshots! 
snapshot -> (last 2 days, etc etc) *general concept*
Logs are more secure, compared to packets that get lost during message passing etc.

 **Activity**

Check for application of paxos and raft in no sql dbs, other applications

### Lamport 
(slides)

