29th oct

Mapreduce- however only for batch
Spark - for real time
- makes use of ram
- hdfs sab use krtay hein
- mahoot not used as spark is there
- make optimization plan for every query
- dag
	- paralellization
	- acylic ie no cycles, no repetition

Tez
Hive allows running sql queries
sql converted to map reduce code
sql is owned by ansi, ib,

- storing hdfs file was not most optimal
- newer formats
	- orc
	- parquet
	- avro

Application layer: DBMS
Logical Layer: Mapping of db tables and blocks
Physical Layer (HDD): Stores blocks

Data stores as bytes in HDD

Serialization is ==the process of converting a data structure or object into a format that can be stored (in a file or database) or transmitted (over a network) and then reconstructed later==. The reverse process is called [deserialization], which rebuilds the object from the serialized data. This is essential for saving program state, sending data between different systems, and efficient data management

Serde combined form: Serde is **a framework for serializing and deserializing Rust data structures efficiently and generically**.

Apache Hive runs ==on a Hadoop cluster==, using a SQL-like query language (HiveQL) to process large datasets stored in distributed file systems like HDFS
Hadoop db --> Hbase

- dev languages are different from infrastructure dev languages
- ubuntu is optimised for max gpu usage
- with vm it takes more time
- 
**Apache Thrift** is a software framework for scalable cross-language services development. It combines a software stack with a code generation engine to build services that work efficiently and seamlessly across various programming languages.


**Flow chart:**

|     | RPC   |           |      |
| --- | ----- | --------- | ---- |
| MR  | Spark | Tez       | LLAP |
| cli | hive  | metastore |      |
|     | hdfs  |           |      |
The Hive Metastore is used for ==**storing and managing metadata** about Hive tables, such as their schema (column names, data types), data location, and partition information==.

**ODBC** (Open Database Connectivity) and **JDBC** (Java Database Connectivity) are both APIs (Application Programming Interfaces) designed to allow applications to interact with relational databases.

| Feature           | ODBC                                                                                   | JDBC                                                                                 |
| ----------------- | -------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Language          | Language-agnostic (C, C++, Python)                                                     | Java-specific                                                                        |
| Platform          | Originally Windows-centric, now cross-platform                                         | Platform-independent (where Java runs)                                               |
| Programming Style | Procedural                                                                             | Object-oriented                                                                      |
| Driver Type       | System-installed drivers                                                               | Java-based drivers                                                                   |
| Performance       | Can be faster for certain tasks, especially data imports/exports in specific scenarios | Optimized for Java applications, generally good performance within Java environments |
**Schema-on-write**
- schema defined before storing data
- **Use Cases:** 
    Traditional relational databases (e.g., SQL databases), data warehouses, and systems where data integrity and predictable structure are paramount.
**Schema-on-read**
- schema is instantiated when reading
-  **Use Cases:** Big data platforms (e.g., Hadoop, data lakes), NoSQL databases, and scenarios where data variety, volume, and rapid ingestion are critical, and the exact schema may not be known or may evolve over time.

==MapReduce is an earlier, disk-based framework for processing large datasets in batches, while Apache Spark is a more modern, faster, in-memory processing engine that handles a wider range of workloads==. Spark was developed as a successor to MapReduce to address its limitations, particularly performance bottlenecks caused by excessive disk I/O.

![](../attachments/Pasted%20image%2020251029120641.png)

Spark
- in-memory processing ie db is in RAM

| Feature                  | Apache Hadoop MapReduce                                             | Apache Spark                                                                                |
| ------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Processing Paradigm      | Primarily batch processing                                          | Batch, streaming, interactive queries, machine learning, graph processing                   |
| Data Processing Location | Disk-based (intermediate results written to disk)                   | In-memory processing (intermediate results cached in memory)                                |
| Speed                    | Slower due to disk I/O                                              | Significantly faster (10x-100x for iterative algorithms)                                    |
| Ease of Use              | More complex programming model (requires custom MapReduce jobs)     | Easier to program with rich APIs in multiple languages (Python, Scala, Java, SQL)           |
| Fault Tolerance          | Achieved through HDFS and re-execution of failed tasks              | Achieved through RDD lineage and re-computation of lost partitions                          |
| Resource Utilization     | Less efficient memory utilization                                   | More efficient memory utilization (caches data for re-use)                                  |
| Real-time Processing     | Not designed for real-time processing                               | Supports real-time data processing with Spark Streaming                                     |
| Interactive Queries      | Requires external tools like Hive or Pig                            | Built-in support for interactive queries with Spark SQL                                     |
| Machine Learning         | Limited support, often requires external libraries                  | Integrated MLlib library for machine learning tasks                                         |
| Graph Processing         | Limited support                                                     | Integrated GraphX library for graph processing                                              |
| Cost                     | Can be more cost-effective for very large, non-iterative batch jobs | Can be more resource-intensive due to memory requirements, but offers better performance    |
| Use Cases                | Large-scale batch processing of historical data, ETL                | Real-time analytics, machine learning, interactive data exploration, complex data pipelines |
**Spark SQL** is a module within Apache Spark that enables users to interact with structured data using SQL queries. It integrates seamlessly with Spark programs and allows for mixing SQL with DataFrame/Dataset API operations.

engines after mapreduce, spark

1. Apache Tez is ==a data processing framework built on top of [Apache Hadoop YARN](https://www.google.com/search?q=Apache+Hadoop+YARN&sca_esv=67a855122d471c80&sxsrf=AE3TifPavQMc89NEzLmEe_f91Zi3FANTVQ%3A1761721701225&ei=Zb0BaanGDZei1fIPqfS9kQo&ved=2ahUKEwjBopr77MiQAxVSFBAIHfNGLmwQgK4QegQIARAE&uact=5&oq=apache+tez+&gs_lp=Egxnd3Mtd2l6LXNlcnAiC2FwYWNoZSB0ZXogMgUQABiABDIFEAAYgAQyBRAAGIAEMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgYQABgWGB5I8xxQkQFYmxtwAXgBkAEAmAGsA6ABrhiqAQcyLTUuMy4yuAEDyAEA-AEBmAILoALxGKgCCsICBxAjGCcY6gLCAg0QIxjwBRgnGOoCGJ4GwgINECMYgAQYJxiKBRjqAsICBBAjGCfCAgoQIxiABBgnGIoFwgILEAAYgAQYkQIYigXCAgUQLhiABMICDhAAGIAEGLEDGIMBGIoFwgILEAAYgAQYsQMYgwHCAggQABiABBixA8ICEBAjGPAFGIAEGCcYyQIYigXCAgoQABiABBhDGIoFwgIQEAAYgAQYsQMYQxiDARiKBcICChAAGIAEGBQYhwKYAwbxBSwrb3HR9RiHkgcJMS4wLjUuMy4yoAeEPrIHBzItNS4zLjK4B-sYwgcEMi0xMcgHMA&sclient=gws-wiz-serp&mstk=AUtExfCvhPoZQWvcjwu-yZTXHbnvKh9a82MQkaS-dxi7AFqxK5pYI9c01DfoMjFTIlXxYtK2fNaQYM87k5gguPZ8dmkQWDrHeNIrYlUB76WqoLjJoe3udFGxAAXOZJu0g_hLkfxLi6kH0O04pTjxxJ23P4r308hEvJpwv0Wh9gk5qmUzdUdllCxckp1sWNleK3-QsMyLBJiDRid3tZ8AkBIZrG_B4Nt9nHWFGTfTts0qsY3M7q3SyUcOATff-55tU-BrIxWK--7d17OIAJOFVOp2Z2f9SIQDB77KjJNXmr-JK-T2lzE7-6_F-kUfQ5cdhNJTjArnArByIwJgxeK21LAJLT3VXi2KqCuKKuwQXSbeBkvj4muLmg8mdrm99dhENfeAkFjxOXp_xx47npx-lRPA4xMXTFCI4sgp0djPCRUnOmI&csui=3) that allows for the efficient execution of complex [directed-acyclic-graphs](https://www.google.com/search?q=directed-acyclic-graphs&sca_esv=67a855122d471c80&sxsrf=AE3TifPavQMc89NEzLmEe_f91Zi3FANTVQ%3A1761721701225&ei=Zb0BaanGDZei1fIPqfS9kQo&ved=2ahUKEwjBopr77MiQAxVSFBAIHfNGLmwQgK4QegQIARAF&uact=5&oq=apache+tez+&gs_lp=Egxnd3Mtd2l6LXNlcnAiC2FwYWNoZSB0ZXogMgUQABiABDIFEAAYgAQyBRAAGIAEMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgYQABgWGB4yBhAAGBYYHjIGEAAYFhgeMgYQABgWGB5I8xxQkQFYmxtwAXgBkAEAmAGsA6ABrhiqAQcyLTUuMy4yuAEDyAEA-AEBmAILoALxGKgCCsICBxAjGCcY6gLCAg0QIxjwBRgnGOoCGJ4GwgINECMYgAQYJxiKBRjqAsICBBAjGCfCAgoQIxiABBgnGIoFwgILEAAYgAQYkQIYigXCAgUQLhiABMICDhAAGIAEGLEDGIMBGIoFwgILEAAYgAQYsQMYgwHCAggQABiABBixA8ICEBAjGPAFGIAEGCcYyQIYigXCAgoQABiABBhDGIoFwgIQEAAYgAQYsQMYQxiDARiKBcICChAAGIAEGBQYhwKYAwbxBSwrb3HR9RiHkgcJMS4wLjUuMy4yoAeEPrIHBzItNS4zLjK4B-sYwgcEMi0xMcgHMA&sclient=gws-wiz-serp&mstk=AUtExfCvhPoZQWvcjwu-yZTXHbnvKh9a82MQkaS-dxi7AFqxK5pYI9c01DfoMjFTIlXxYtK2fNaQYM87k5gguPZ8dmkQWDrHeNIrYlUB76WqoLjJoe3udFGxAAXOZJu0g_hLkfxLi6kH0O04pTjxxJ23P4r308hEvJpwv0Wh9gk5qmUzdUdllCxckp1sWNleK3-QsMyLBJiDRid3tZ8AkBIZrG_B4Nt9nHWFGTfTts0qsY3M7q3SyUcOATff-55tU-BrIxWK--7d17OIAJOFVOp2Z2f9SIQDB77KjJNXmr-JK-T2lzE7-6_F-kUfQ5cdhNJTjArnArByIwJgxeK21LAJLT3VXi2KqCuKKuwQXSbeBkvj4muLmg8mdrm99dhENfeAkFjxOXp_xx47npx-lRPA4xMXTFCI4sgp0djPCRUnOmI&csui=3) (DAGs) of tasks==. It improves upon the older MapReduce system by enabling more complex data flows and providing performance optimizations like runtime reconfiguration and dynamic physical data flow decisions.

All communication via RPCs.

bin - binaries needed for execution
sbin- system users binaries

d is for extra users

if data locality can not be acheieved, hadoop transfers data over network to another node.
list one reason why data locality might not be achieved
is this load balancing
ans was no
