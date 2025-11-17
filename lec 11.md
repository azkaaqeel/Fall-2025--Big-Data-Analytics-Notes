*27th October*

Topics left
- spark + kafka
- hive
- hbase
- mongodb
- redis
benchmark on big datasets

**HDFS**
- worm: write once, read-many-times storage pattern
- commodity hardware ie no server machines
	- 16-64 gb
	- ssd/hdd upto 2tb, ssd for namenode
	- 1gbps min for internet
	- linux
- works on batch, not real time data


**Namenode**
- store and manage the hdfs file system namespace
- maintain block mappings
- handle client requests
- monitors health of data nodes
- stores metadata persistently
	- **FsImage**: ss of file system metadata
	- **EditLog**: a log of recent changes to file system

Why are taking ss of namenode and not datanodes? Because datanode can be easily replaced.

- namenode machine should be good- server
- work a lot -> hence we have secondary namenode to share workload

- The **client never contacts DataNodes directly at first**.
- The client first sends a **request to the NameNode** asking for:
    
    - File metadata (where the file blocks are located) — in case of a **read**.
    - Permission and block placement information — in case of a **write**.


| Operation | Step 1                                      | Step 2                                        | Step 3                                   |
| --------- | ------------------------------------------- | --------------------------------------------- | ---------------------------------------- |
| **Read**  | Client → NameNode (ask for block locations) | NameNode → Client (returns DataNode list)     | Client → DataNode (reads data directly)  |
| **Write** | Client → NameNode (request to create file)  | NameNode → Client (returns DataNode pipeline) | Client → DataNode (writes data directly) |
### 1. **Client ↔ NameNode**

- All metadata operations happen via RPC.
    
- Examples:
    
    - `create()`
    - `open()`
    - `getBlockLocations()`
    - `rename()`
    - `delete()`
        
- The client sends these RPCs to the NameNode to get metadata or permission to perform actions.
### 2. **Client ↔ DataNode**

- RPCs are also used to establish and manage data transfer connections.
- Example: When writing a file, the client uses RPC to **initiate** communication with DataNodes before sending actual data packets (which use streaming protocols after setup).
### 3. **NameNode ↔ DataNode**

- DataNodes regularly send **heartbeats** and **block reports** to the NameNode using RPC.
    
- The NameNode can send commands like:
    
    - **replicate this block**
    - **delete that block**
    - **send block report**

Secondary Namenode's primary disadvantage is lag, the time delay as it behind + manual recovery

The problem in this approach is single point of failure.
If namenode goes down, hdfs became out of access (extremely rare)

HDFS HA introduces **two NameNodes**:

1. **Active NameNode** — handles all client requests.
2. **Standby NameNode** — stays synchronized and ready to take over automatically if the active one fails.

Both NameNodes share the same **namespace state** (metadata) so that failover can happen **seamlessly and quickly**.

All block reports go to both namenodes

Zookeeper takes care of everything
eg if namenode crashes, then it is responsible of electing namenode

Disadvantage:
- too many namenodes

read-your-write -> faster write

**Federation:** many clusters of namenodes
- big data applications make use of federations
- each has its own namespace that it manages
- why is federation applied? to scale the system