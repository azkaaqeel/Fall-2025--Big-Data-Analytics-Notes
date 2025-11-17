*24th August*
### Analytics vs. Analysis
No standard answer
**Sir's pov:**
Analysis is more general, while analytics is a technical term. Not much difference.

GPT:
- **Analysis** = the act of examining data to answer a specific question (one-time, ad hoc, focused).
    
- **Analytics** = the broader discipline of using methods, tools, and systems to generate insights continuously (systematic, ongoing, technology-enabled).

Using data ---> ML ---> Predictive Model (to understand hidden patterns of data and use it)

### Categories of Analytics

1. excel --> basic analysis
2. R/python --> statistics
3. Datawarehousing: the practice of collecting, organizing, and storing large amounts of data from different sources into a **central repository** so it can be easily accessed and analyzed.
4. BI

DB not ready for analytics. 
DB ---> DWH (where data is ready for analytics, mostly cloud-based, Data Lakes)

*Google*:
Data lakes are ==centralized repositories that store massive amounts of raw data in its native format, accommodating structured, semi-structured, and unstructured data from diverse sources==
Data fabrics are ==unified data management architectures that provide seamless, governed access to data across diverse environments like on-premises and cloud==

Database fulcrum
Oracle is outdated, traditional db

Two fields
1. **Business Analyst** ( should have an understanding of tech as everything is now cloud based )
2. **Systems Analyst**

### Distributed Computing

Cores in CPU: # of individual processing units
RAM: data fetched and kept for usage in a session
Static RAM vs Dynamic RAM: DRAM keeps refreshing

### Defining Big Data
![](../attachments/Pasted%20image%2020251013144515.png)


Big data is ==an enormous and complex collection of structured, semi-structured, and unstructured data that grows exponentially and cannot be managed by traditional data processing tools==. It is often defined by the "V's
- **Volume:** the amount of data generated and stored e.g tera/perabytes of log data from ecommerce websites
- **Velocity:** refers to the **speed** at which data is generated, collected, and processed. e.g real time analytics, decision making in stock market
- **Variety:** the different types of data and formats eg structured (dbs), semi-structured (xml, json), unstructured (videos), eg source=tweets
- **Veracity:** refers to the accuracy, relevance and trustworthiness of data. analysis is as good as what data is given (garbage in garbage out applies to big data too), hence proper cleansing, validation and governance is needed to maintain data integrity.
- **Value:** usefulness of data in actionable insights, business benefits eg improved decision making, better customer exp. the value of data lies in the insights that can be extracted and not just the mere number of count

Traditional DBs can store big data, but tables grow large and fetching data is slow, performance is compromised. Managing data is troublesome, primary difficulties:
	1. acquisition
	2. storage
	3. search
	4. share
	5. analytics
	6. visualization
3. Mashey popularized the term *big data*.

Note: Data governance means **setting internal standards—data policies—that apply to how data is gathered, stored, processed, and disposed of**. It governs who can access what kinds of data and what kinds of data are under governance.

#### Big Data Use Cases

1. **Optimize Funnel Conversion**  
    Analyze user journeys (clickstreams, session data, web analytics) to increase conversion rates.
    
2. **Behavioral Analytics**  
    Study user actions (app logs, browsing history, purchase data) to predict next moves or preferences.
    
3. **Customer Segmentation**  
    Group users based on demographics, behavior, and purchase patterns from CRM and transaction data.
    
4. **Predictive Support**  
    Use historical issue logs and support tickets to forecast and prevent future system failures.
    
5. **Market Basket Analysis & Pricing Optimization**  
    Use POS (point of sale) data and transaction histories to find “customers who bought X also bought Y” patterns.  
    Adjust prices dynamically using demand and seasonality data.
    
6. **Predict Security Threats**  
    Analyze firewall logs, network packets, and intrusion data to identify anomalies and attacks.
    
7. **Fraud Detection**  
    Monitor transaction streams, login attempts, and behavioral patterns to catch irregular or fake activities.
    
8. **Industry-Specific Solutions**  
    Build tailored analytics — e.g., patient data in healthcare, trade data in finance, or sales trends in retail.

- **Vertical Big Data Use Cases** = Industry-specific (Finance, Telecom, Healthcare, etc.)
    
- **Horizontal Big Data Use Cases** = Common across industries (marketing, analytics, optimization)
    

![](../attachments/Pasted%20image%2020251013020038.png)

Together, they show that **Big Data creates value across all sectors**, improving **decision-making, efficiency, and customer experience**.


#### Why BDA can fail?

Why BDA can fail? 
• Asking the wrong questions and solving the wrong problem.
	Teams collect and analyze data without a clear understanding of the **business problem** they’re trying to solve.
• Lack of right data 
	Missing, noisy, inconsistent, or biased data leads to inaccurate insights.
• Lack of right talent 
	A team with only IT staff but no data scientists will struggle with advanced analytics or machine learning
	A team with no system aware staff will also struggle
• Not deploying products – we think deployment is the last step (DevOps) • Not involving the business 
• Selection of the wrong technology stack – lack of resource optimization • Indifference to technological requirements

#### BDA is not Disruptive Now – Not Scary Anymore

- Cloud solutions have removed hardware/software limitations
- Failure today is not due to tech barriers but due to planning, data, or alignment issues    
- BDA is now accessible and scalable through cloud technologies
    

#### BDA Project: Generic Process

1. **Understand Business Operations**  
    Know how the organization functions; identify key goals, workflows, and constraints.
    
2. **Define the Big Data Business Problem**  
    Clearly state the issue or opportunity to address — e.g., customer churn, fraud detection, or process optimization.
    
3. **Do a Benefit Analysis**  
    Check alignment with business goals; assess if insights are actionable; weigh short-term vs. long-term benefits.
    
4. **Measure Risk**  
    Ask: “What happens if we don’t act?” Identify pain points and quantify losses or missed opportunities.
    
5. **Study Previous Successful Use Cases**  
    Review internal/external examples to learn best practices and avoid common pitfalls.
    
6. **Review BDA Implementation Options**  
    Compare tools and platforms; cloud-based architectures often give better flexibility and cost-efficiency.
    
7. **Implement**  
    Deploy solution, integrate with business workflows, monitor performance, and continuously improve.
*sir says one should know how to make a flow chart of this*

https://ambitious-list-e34.notion.site/Lecture-2-1-Linux-Scripting-26e60d4b1f5680feaf37ef970a1a9a59 zehra's scripting notes

| Layer          | Role                   | Example Tools                        |
| -------------- | ---------------------- | ------------------------------------ |
| Data Sources   | Where data originates  | Twitter, sensors, CRM                |
| Infrastructure | Store & manage data    | Hadoop, MongoDB, AWS                 |
| Processing     | Clean & transform data | Spark, Flink, Talend                 |
| Analytics      | Extract insights       | R, TensorFlow, Hive                  |
| Visualization  | Present results        | Tableau, Power BI                    |
| Applications   | Use insights           | Fraud detection, recommender systems |
| Cross-Layer    | Connect everything     | Kafka, ElasticSearch                 |
**Cross-layer tools = connectors, searchers, and managers** that keep the whole Big Data ecosystem working together.
#### Hadoop

*hadoop breaks our data files into small chunks and stores across nodes, replicates for fault tolerance etc*
*Instead of sending data to your program, Hadoop sends your program to where the data lives. each node runs a small piece of the code (map) to its chunk*

- Origin: Based on **Google’s MapReduce & BigTable** concepts; developed by **Doug Cutting (Yahoo)**.
- Best for **large-scale, batch processing** tasks that are **computationally intensive** and not time-critical.
- **Removes management overhead** by automating data distribution and fault handling.
- **Fault tolerant:** If one node fails, data is replicated and computation continues.
- Runs on **commodity hardware** (cheap machines → scalable clusters).
- Supports **different configs for different hardware** (heterogeneous clusters).
- In BDA, **network is a bottleneck**, so Hadoop processes data **where it resides** (data locality → minimal communication delay).
#### Hadoop Ecosystem Components

![](../attachments/Pasted%20image%2020251013152410.png)

**Core:**

| Function    | Hadoop Component | What It Does                                     |
| ----------- | ---------------- | ------------------------------------------------ |
| **Store**   | HDFS             | Splits & stores huge data safely across machines |
| **Process** | MapReduce        | Runs computations in parallel across machines    |
| **Manage**  | YARN             | Handles resources, scheduling, and monitoring    |

**Data Collection:**

- **Flume:** Collects & moves large log data to HDFS.
- **Sqoop:** Transfers data between Hadoop & relational databases.

**Data Processing & Querying:**

- **Pig:** Scripting language for processing (simplifies MapReduce).
- **Hive:** SQL-like query interface for structured data.
- **Drill:** For interactive, low-latency queries.
    
**Machine Learning & Analysis:**

- **Mahout:** Scalable machine learning library (e.g., clustering, classification).

**Coordination & Management:**
1. ZooKeeper is a **coordination service** that keeps **distributed systems in sync**.  In a Hadoop cluster, many nodes and services must agree on _who is doing what_, _who is leader_, _who is alive_.  ZooKeeper handles that.
2. Ambari is used to **set up, monitor, and manage the entire Hadoop cluster** — kind of like a **control panel** or **dashboard** for Hadoop.

**Data Serialization & Cross-Language Support:**

- **Avro:** Data serialization (JSON-like).
- **Thrift:** Cross-language communication service.

**Columnar Storage:**

- **HBase:** NoSQL column-oriented database built on top of HDFS for real-time read/write access. 
	- modeled after Google's Bigtable
	- leverages fault tolerance and data storage of hdfs

**Workflow Automation:**

- **Oozie:** Manages workflow scheduling and dependencies between Hadoop jobs.
#### Note – Big Data Implementation Summary

- **Not Plug & Play:**  Big Data systems require configuration and integration — not ready-to-use out of the box.
- **Needs Right Skill Set & Planning:** Success depends on team expertise, technical setup, and sound business decisions — not just tools.
- **Data Management Layer:**
    - **HDFS** → Distributed file storage.
    - **HBase** → NoSQL database for fast read/write on large datasets.
- **Processing Frameworks:**
    - **MapReduce / Spark** → Batch & parallel data processing.
    - **Oozie** → Workflow scheduling and pipeline automation.
- **Development / Query Layer:**
    - **Hive** → SQL-like interface for querying and managing large datasets on Hadoop.
- **Visualization / Business Intelligence:**
    - **Tableau, Power BI, SiSense, MicroStrategy** → Tools for dashboards, analytics, and reporting.

#### Big Data Techniques 

- **Parallel Processing:** Multiple CPU/GPU cores execute tasks simultaneously for faster performance.
- **Distributed Computing:** Tasks split across many networked machines (e.g., Hadoop, Spark).
- **High-Performance Computing (HPC):** Supercomputers/clusters optimized for large-scale AI or scientific workloads
- **Motherboard:** Connects all hardware components.
- **DRAM:** Fast temporary memory for active processes.
- **Cache:** Ultra-fast CPU memory storing frequently accessed data.
- **SSD/HDD:** Long-term storage; SSD faster, HDD cheaper.
- **GPU:** Handles large-scale parallel math operations (AI/ML).
- **In-Memory Processing:** Keeps data in RAM for faster computation (used in Spark).
- **Columnar SQL Access:** Stores data by columns for faster analytical queries (Parquet/ORC).
- **NoSQL Databases:** Handle unstructured or semi-structured data (MongoDB, Cassandra, HBase).
- **Containerization (Docker):** Packages apps into portable, isolated environments.
- **Lambda Architecture:** Combines batch + real-time data processing layers.
- **Kappa Architecture:** Stream-only real-time data processing.
- **HTAP:** Hybrid systems supporting transactional + analytical processing together.
- **Cloud Computing:** On-demand scalable computing via AWS, Azure, GCP.
- **High-Speed Networks:** Enable rapid data transfer between distributed nodes.
- **AI & Data Science:** Use parallel/distributed computing and GPUs for ML & analytics.
- **Multithreading:** Multiple threads execute simultaneously on multi-core CPUs.
- **Task Scheduling:** OS distributes processes efficiently across CPU cores.
- **Background Processing:** Runs secondary system tasks concurrently without slowing main apps.
- **Application Performance:** Multi-core utilization speeds up games, ML, and video editing.
- 