17th nov

you can use .partition to partition at hardware level
you can also shuffle

Hadoop intermediate data persists on hard disk -> highly repetitive, 
Spark gives option

Hadoop has no partitioning, no structure. Ab hadoop shayad istemal he hive keliye horaha hei.

Spark 2 main things
1. transformation
2. action 
	1. collect (dag is used)


- hbase long term good
- spark has no apni db, no consistency 


1 rdd ke multiple partitions bansakte

In Apache Hadoop, a **Resilient Distributed Dataset (RDD)** is ==the fundamental data structure used by the Spark processing engine, which can run _on top_ of the Hadoop ecosystem==. RDDs address the inefficiencies of traditional Hadoop MapReduce for iterative and interactive tasks by enabling **in-memory, fault-tolerant, parallel computation**.