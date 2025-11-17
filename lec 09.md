*29th Sept, 2025*

BDA timeline

- scaling up on single machine
- scaling out ie distribution, drawbacks:
	- need a controller
	- bandwith suffers
	- failure management
- most common thing to do w data is SQL

A Storage Area Network (SAN) is ==a high-speed, dedicated network that connects multiple servers to a pool of shared storage devices, providing block-level data access and appearing to the operating system as directly attached storage==

Disadvantages:
1. expensive
2. high maintenance
3. latency suffers --> not ideal for BDA, suited for niche tasks 


**Hadoop** solves the big data problem by distributing massive amounts of data and processing workloads across a cluster of inexpensive commodity hardware, rather than on a single, expensive machine. It uses distributed storage (HDFS) to store data in blocks across nodes and parallel processing (MapReduce and YARN) to break down computations into smaller, simultaneous tasks that run on the same nodes where the data resides, making it highly scalable, fast, and cost-effective for handling Big Data

BDA storage can't be well thought of be using filters, complex formulas as the data is coming w high velocity

Map Reduce splits processing jobs and sends them to the data blocks as moving data is much harder


Data -> Key-Value pairs -> Map Function  -> Key-Value pairs -> Shuffling (bw the nodes) -> Reduce

Application-level shuffling according to your use case

- hadoop spark better than flink
- can be qs in exam
- cloud not a proper pipeline