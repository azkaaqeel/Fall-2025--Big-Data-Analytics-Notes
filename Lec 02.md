27, August

**Docker**
- used by industries, for containerization
- works on linux, for windows use hyper-v for docker configuration (will take efforts, boot & reboot, add flags, will need 16gb ram machine ) advised to keep OS ubuntu, windows has a lot of challenges

Cloud Computing is doing everything that BDA encompasses.

**High failure rate in BDA projects due to:**
- need to have multiple databases, different variety i.e. images, text etc (relation & non relational)- * Where, when, and how to store and process data*
- multiple users exist, will have different querying time and queries etc- *Secure access and sharing*
- most things are distributed- one task divided in multiple nodes, potential issues:
	- synchronization
	- latency
	- concurrency
	- can have parallel processing within one node
- Provenance: tracking data origin, ownership, and transformation history

- Analytics is done for Business Problems
- Synergy between business & development is challenging
- Strategies needed, configuration needed for different services (MongoDB, redis etc) and communication to be established
- To power BI, your BDA is foundational.

**Why BDA can fail?**
- unclear business problems
- no access to data
- lack of right talent - cs kids dk systems
- devops is not considered
*more, refer to slides*

**Disruption**
- due to cloud solutions, things are easier & not as scary
- failure is not due to hardware or software limitations- thanks to cloud
- BDA Project Generic Process  (*you should know how to make a flow chart of this*)

*refer to slides for BDA landscapes*

- Apache Hbase & Cassandra --> non relational, columnar dbs
- Analytics Infra: you give data, they work on it
- Infrastructure is one of the greatest offering in BDA
- Cloud offers infra- expensive though
- Cheaper to make your own infra, a lot of companies do that ie IaaS
- if there is too much data, mongodb struggles in a distributed setting
### Distributed Systems

- multiple nodes (computers, mobiles)
- fog computing: Fog computing is ==a decentralized computing architecture that extends cloud computing services by bringing computation, storage, and communication closer to the network edge and data sources, rather than relying solely on a centralized cloud==.
- work is divided among node
- Daemon: main process
- Client Sever Architecture/ Master-Slave (multiple nodes to communicate)
- how will nodes communicate with each other? different networks exist
	- backbone
	- gpt: Nodes in a distributed setting communicate ==by passing messages over a network using communication protocols like TCP/IP and HTTP== to achieve various goals, such as [request-response](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=request-response&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIBBAC&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3) interactions, [broadcasting](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=broadcasting&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIBBAD&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3) information, or [multicasting](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=multicasting&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIBBAE&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3) to a group. This communication can occur through direct [message passing](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=message+passing&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIAxAB&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3), [remote procedure calls (RPCs)](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=remote+procedure+calls+%28RPCs%29&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIAxAC&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3), or higher-level methods like using [message queues](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=message+queues&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIAxAD&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3) or [event-driven systems](https://www.google.com/search?cs=0&sca_esv=1c3d4a504141976f&sxsrf=AE3TifMCH85-6gNjWMUEe92Ap_u5-58a0A%3A1756278439439&q=event-driven+systems&sa=X&ved=2ahUKEwjny-iDt6qPAxUlcKQEHYwjE94QxccNegQIAxAE&mstk=AUtExfD1nsmcs3bYksuGqk_MLpSdpe9RRzy5LTvc1BT-kA6OlVOUt3FWzNBV7erscOSz6Y2pEL4vbrNuJgk9f_dztY12H3bpgWIoNws2Hi-uNTYAcGZFxl1MOYwASMp_be4EDxeDbOBUdHekxX9i3pNz75DuypPnyUPB04GfJRAFfGl958c7pJkAvRPtS2ukxVBNZPfP2HMtSXF18V0HYVTsr_xM9Ay9MmbnuEp_Yk0NoXNTp-nKe64mB0QhL0yn1oPgEU1nXnyZBq6j9l3ywsn9iOYnCmlm6fpDUpghCYbT6RFs6wK68PRQY0Prl9LMxXKb6g&csui=3).
	- routers & switches to communicate
	- bandwidth to measure speed, bits/second
### Architectures
1. Client-Sever
2. Peer-to-Peer: In a P2P network, each computer can act as both a client and a server, sharing resources directly with other peers without a centralized server.

**Terminologies/Models**
1. Cluster: In cloud computing, a cluster model ==uses a group of interconnected servers (nodes) that function together as a single, unified system to perform tasks==
2. Grid

### Distributed Basics

1. Daemon starts, divides task according to your query
2. Data, then work divided by daemon, assigned to all nodes.
3. Server starts, clients follow, the communicate w each other
4. Concurrency: Concurrency is ==the ability of a system to handle and execute multiple tasks over overlapping time periods, not necessarily at the exact same moment, by interleaving or time-sharing their progress==
5. Clocks ( each PC has its own clock, synchronization of their clocks is important)
	- *No shared clock* (there exist algorithms for sync)
6. Failures: nodes can go down, what happens next? has the node been sending data? server reassigns work left etc.
7. Transparency: Isolation, the principle that hides the system's distributed nature from its users, making it appear as a single, centralized system.
8. Scalability: should be able to add or remove nodes as per need, without affecting existing system
9. Fault tolerance: if one node go downs, user should be isolated from that, other nodes remain unaffected. Copying of data is done.
	1. CAP theorem: The CAP theorem states that ==a distributed data store cannot simultaneously provide all three guarantees of Consistency (all reads see the most recent write), Availability (every request gets a response), and Partition Tolerance (the system operates despite network failures)==.
10. Resource Sharing: Hardware (CPU, memory, storage) and software resources are shared among nodes.
11. Consistency: 
	- copy of data should be up to date


### Protocols
1. TCP/IP 
	 - DS: Packets, with raw data bytes
	 - Protocols: TCP, UDP
	 - Speed is low
	 - Performance is good as handshaking protocol is used.
2. RPC
	- most commonly refers to ==Remote Procedure Call==, a distributed computing protocol that allows a program to call a function or procedure on another computer in a network as if it were a local call, abstracting away the network communication details for the programmer.
	- Performance average compared to TCP/IP
3. GRPC
	 - gRPC is ==an open-source, high-performance Remote Procedure Call (RPC) framework that uses Protocol Buffers for efficient, language-agnostic data serialization and HTTP/2 for fast transport==
4. REST API
	 -  REST API, or RESTful API, is an Application Programming Interface (API) that adheres to the architectural style principles of Representational State Transfer (REST). REST is a set of guidelines for building web services that emphasize simplicity, scalability, and statelessness.


**Quiz!!** (done together in class)
Clock Synchronization is done by NTP 
Distributed file system -> HDFS
Which problem is associated w achieving agreement among dist nodes -> Byzantine Generals Problem
Lamport timestamps are used to manage logical workflow
Byzantine failure is hardest to detect
Vector clocks improve upon Lamport clocks by ==enabling the detection of concurrent events==—those that are not causally related—rather than just establishing a partial order
Paxos Algorithm is used for leader election when server goes down


Should know linux basic file system etc

#### Big Data workflow

![](../attachments/Pasted%20image%2020251013171217.png)
**Data Lake**
- A **Data Lake** is centralized storage for all types of data (structured, semi-structured, unstructured, raw) (all data is dumped here)
- Stores data before analysis, allowing flexible processing and querying later.
 **Sources**
- **Real-time ingestion:** Continuous data flow (social media, sensors, transactions).
- **Micro-batch ingestion:** Small data chunks collected periodically.
- **Batch ingestion:** Large datasets uploaded at scheduled times.
**Core Layers**
- **HDFS Storage:** Base layer storing raw data across multiple nodes.
- **Distillation Tier:** Cleans, filters, and formats raw data for analysis.
- **Processing Tier:** Executes computations using frameworks like MapReduce or Spark.
- **In-Memory / MPP Databases:** Enables fast analytical querying.
- **Workflow Management:** Controls sequence of data jobs (e.g., Oozie, Airflow).
- **Unified Data Management:** Handles metadata, data quality, governance, and access policies.
- **Unified Operations Tier:** System monitoring, performance, and resource management.
**Insights / Action Tier**
- **Real-time insights:** Instant analytics using streaming data.
- **Interactive insights:** On-demand querying via SQL or NoSQL.
- **Batch insights:** Periodic reports via MapReduce or Hive.


### Big Data Pipeline

|Stage|Purpose|Example Tools|
|---|---|---|
|Data Sources|Collect raw data|IoT, social media, CRM|
|Data Acquisition|ETL process|Kafka, Spark, Sqoop|
|Data Storage|Save structured/unstructured data|HDFS, HBase, Cassandra|
|Data Analysis|Process & query data|Spark, Hive, Impala|
|Visualization|Display insights|Tableau, Power BI|
#### BDA Evolution

| Era                        | Architecture              | Tools                                               | Data Type                      | Output                               | Role of AI/LLMs                     |
| -------------------------- | ------------------------- | --------------------------------------------------- | ------------------------------ | ------------------------------------ | ----------------------------------- |
| **Classic BDA (2010s)**    | Hadoop-based Data Lakes   | Hadoop, Hive, Spark                                 | Structured/Semi-structured     | Batch reports, dashboards            | Minimal, manual SQL                 |
| **Modern BDA (2020s)**     | Cloud Data Lakes & Fabric | Spark Streaming, Snowflake, BigQuery                | Structured + some unstructured | Real-time dashboards, ML predictions | ML integration, partial automation  |
| **BDA + LLMs (2023–2025)** | Intelligent Data Fabric   | LLMs, RAG, Vector DBs, Databricks, Snowflake Cortex | All                            | Conversational & predictive insights | LLMs automate, summarize, recommend |
Traditionally (2010s), BDA meant using frameworks like Hive, Spark Hadoop to 1) store, 2) process, 3) analyze. everything was manual.

Modern Era, volume of data increased, used ML models inside data pipelines, systems begin to predict outcomes. Not just "what happened", now the future could be predicted "what could happen"

Now, 23-25 era, LLMs can:
- **Generate queries** automatically when you type a natural-language question.  
    → “Show me monthly revenue trends for 2024” → AI writes and runs the SQL.
- **Summarize massive datasets** → LLMs read analytics results and produce plain-English summaries.
- **Automate data wrangling** → AI cleans, labels, and transforms messy data.
- **Recommend insights** → Suggest patterns or anomalies you didn’t ask for.
- **Bridge structured + unstructured data** → Combine tables + text + images for richer insights.
- **Enable conversational analytics** → You chat with your data system instead of coding.
now BDA answers “**What happened? What will happen?**” and even “**What should we do next?**”

##### Scaling
1. Scale-Up (Vertical Scaling): Increasing the capacity of a single machine (CPU, RAM).
2. Scale-Out (Horizontal Scaling): Adding more distributed nodes to a cluster. **for bda this works better, 1) fault tolerance, 2)linear scalability 3) cost efficient 4) elasticity**
3. **In-Memory Spark**: Performs computation in RAM instead of disk, reducing latency and improving performance.
	- **Hadoop MapReduce** had three main problems:

	1. It wrote intermediate results to disk after every step → **very slow**.
	2. It was hard to program (needed Java and complex logic).
	3. It couldn’t handle real-time or interactive processing — only batch jobs.
    
- **Spark**, on the other hand, **keeps data in RAM (memory)** between steps.
	- **In-Memory Processing:** Keeps data in RAM instead of saving to disk every step → 10x to 100x faster.
	- **Multi-Mode Processing:** Can handle batch, stream, machine learning, and graph data — all in one framework.
	- **Easy APIs:** Works with Python (PySpark), Java, Scala, and R → no need for heavy Java MapReduce coding.
	- **Real-Time Capability:** Processes live data streams (like Twitter feeds or sensor data).
#### GPU vs CPU

![](../attachments/Pasted%20image%2020251013174338.png)

#### NoSQL DBs
 “Not Only SQL” – flexible, non-relational data stores. Characteristics:
- No fixed schema or joins
- Scales horizontally
- Relaxes ACID (Atomicity, Consistency, Isolation, Durability) properties, adheres to CAP theorem (Consistency, Availability, Partition tolerance)
**Types:**
- Document-based (MongoDB)
- Key-Value (Redis)
- Columnar (Cassandra)
- Graph (Neo4J)
NewSQL: Combines NoSQL scalability with ACID compliance.

![](../attachments/Pasted%20image%2020251013174629.png)

Lecture 1.2 refer to slides 59-64 for use case wise architectures.

![](../attachments/Pasted%20image%2020251014231137.png)