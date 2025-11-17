8th October
YARN: Yet another resource

 Metadata management
metadata stored in namespace

**controller namenode**

**slave** - **datanode**
- work
- feedback

**Yarn- Resource Manager**
- resources


- every 128 mb block of hdfs has a namespace size of 158 bytes in namenodes
- hdfs slide error last line (written 143.05 bytes, actually megabytes)
- memory stored on namenode


#### Datanode tasks
1. **Namespace management**
- maintains the entire hdfs directory structure
2. **Block Management**
- each file is mapped to its blocks
- each block is mapped to its data nodes
3. **Replication Control**
- ensures that every block has configured the replication factor
4. **Metadata persistance**
- fs image- takes snapshot of the namespace
- editlog- records recent changes
5. **Client Coordination & Access Control**
6. **Block Storage & Retrieval**
7. **Block Reporting**
8. **Heartbeat Transmission**
9. **Data Replication & Deletion**
10. **Data transfer between datanodes** (during map reduce)
11. **Application lifestyle management**
12. **Fault Tolerance & Recovery**
13. **Resource Monitory and Reporting**

**Container Management**
1. resource monitoring
2. node health monitoring
3. log aggregation
4. communication with app master