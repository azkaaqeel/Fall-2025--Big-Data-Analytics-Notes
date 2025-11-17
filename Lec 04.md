*3rd Sept, 2025*

NewSQL databases represent an evolution of traditional SQL (relational) databases, aiming to combine the strengths of both SQL and NoSQL databases. The core distinction lies in their approach to scalability and performance while maintaining transactional integrity.

On cloud platforms, you have access to both NoSQL and ==SQL databases==, which offer different strengths for various applications. NoSQL databases provide flexible schemas, horizontal scalability, and are ideal for large, rapidly evolving datasets in cloud-native applications. SQL databases remain crucial for structured data, offering ACID compliance and powerful query capabilities, with cloud providers offering managed services for both types.

Hadoop vs. new sophistical technologies

Hadoop is a tested tech that is stable for long term-basis
The newly created technologies are created instantly for profit etc.
#### Why is there a need for load balancing?

Many queries come, query patterns differs and task is divided among nodes. Every node has data, and task is divided acc to data among nodes. Some nodes will process asap while some take time, therefore need for load balancing to ensure load is balanced. (makeshift)


### Communication among nodes

1. **Unicast**
**Routing messages of a unicast communication in the network is quite simple.** Note that the destination is explicitly defined in the unicast messages. Thus, the routers only look up the routing table to forward the message to the next routing node or the destination itself.

**Several application protocols employ unicast as the default addressing method.** Some examples of these protocols are HTTP, Telnet, FTP, and SMTP. In such a way, we can concretely see unicast communications occurring on everyday use of the network, such as when we browse sites or download files on the Internet.
![](../attachments/Pasted%20image%2020250903115444.png)
2. **Broadcast**
**In most cases, broadcast messages aren’t routed, being restricted to a single logical network.** However, sometimes broadcast domains may be necessary. So, in these scenarios, routers can forward broadcast messages to each host of a broadcast domain using several unicast messages. Alternatively, routers can also flood all their interfaces with broadcast messages.

**Broadcast has multiple applications.** One relevant example is ARP, which maps dynamic defined IP addresses to permanent physical addresses of devices. DHCP is another example that uses broadcast to enable a client to locate and receive IP offers from the DHCP server in a network. We can identify other examples in protocols of Microsoft’s machine browsing and NTP.
![](../attachments/Pasted%20image%2020250903115609.png)

3. **Multicast**
**Multicasting addresses messages for a specific group of devices in a network.** Note that, even if a group contains all the devices in a network, multicast is theoretically different from the broadcast. This difference consists that, in the multicast case, devices effectively subscribe to receive messages. In the broadcast case, however, devices receive messages regardless of whether or not they want to.
![](../attachments/Pasted%20image%2020250903115805.png)
4. **Anycast**
**The anycast addressing method forwards messages to a single device of a specific group of devices.** Typically, considering the sender’s position, the topologically nearest device of the aimed anycast group will receive the message.
![](../attachments/Pasted%20image%2020250903120034.png)


![](../attachments/Pasted%20image%2020250903120053.png)


Images from[ here ](https://www.baeldung.com/cs/multicast-vs-broadcast-anycast-unicast)


#### kafka
Apache Kafka is ==an open-source event streaming platform used to build real-time data pipelines, stream processing applications, and data integration systems==. It allows for durable storage and real-time processing of event streams, scaling to handle vast amounts of data by operating as a distributed system of servers (brokers) that manage topics and partitions. Kafka enables different applications to communicate by reliably sending and receiving streams of data, making it suitable for tasks like log aggregation, real-time analytics, and building event-driven architectures.

popular tool! extremely important, extensively used.

#### zookeeper
management service for configuration, manages hadoop clusters.

Apache ZooKeeper is ==an open-source, high-performance coordination service for distributed applications, providing centralized services for configuration, naming, synchronization, and group services==. It offers a file system-like hierarchical data structure to store coordination data, ensuring consistency through atomic operations and a [Zab consensus protocol](https://www.google.com/search?sca_esv=bfcc81ce666b91db&cs=0&sxsrf=AE3TifOitZxPhrtPiDuXkE6mQKFG81yldw%3A1756883154411&q=Zab+consensus+protocol&sa=X&ved=2ahUKEwjB3bLig7yPAxWdUKQEHZINPdkQxccNegQIBBAB&mstk=AUtExfCVyky86fQ-OP8ohiyyWwKY4p3mJmOhERsMjsAr888t1Y-i8VFGT7PmV2B_ajNAXJv-HFl93cFwlGwT_IlSypphEaNMDZxOi0ZL9nx7NAkFPX6kp73W0Y5Jpb_ysDCMENNBPAtg4wQ__0z5OtRlsBRTVuA8bZhQMAozahXD5QlfwALry_-68nmDAr4TOfAJ8CdrEgLlm8K1c5bNg9yYbZdqcXRmbLT__kqUrqQ3XXbgBSldxQDkJoxSAl7_K841Ajku6d2Im5qL1Oi2-Di1PKhVFmoZPUIwox5ju5zaDqluhw&csui=3). ZooKeeper runs as a cluster called an "ensemble" with a leader and followers, enabling reliable and fault-tolerant management of distributed systems, with notable usage in frameworks like Hadoop and HBase.

#### kubernetes

Kubernetes is ==an open-source platform that automates the deployment, scaling, and management of containerized applications==. Also known as K8s, it was originally designed by Google and is now maintained by a large community. Kubernetes provides features like automatic deployment, scaling to meet demand, self-healing capabilities, service discovery, and load balancing
### Clock

for nodes to agree on time to order events/schedule tasks

1. **Cristian's Algorithm** is a clock synchronization algorithm is used to synchronize time with a time server by client processes. This algorithm works well with low-latency networks where [Round Trip Time](https://en.wikipedia.org/wiki/Round-trip_delay_time) is short as compared to accuracy while redundancy-prone distributed systems/applications do not go hand in hand with this algorithm. Here Round Trip Time refers to the time duration between the start of a Request and the end of the corresponding Response.
2. Berkeley:
	1. no machine has perfect time
	2. one polls, calculates average and informs how much each to need adjust
3. The Network Time Protocol (NTP) is ==a networking protocol that synchronizes the clocks of computer systems to a shared time source==
	1. based on hierarchical strata (levels) & round-trip time estimation


mid-term/final --> no answer sheets, box, general qs w answers

#### Logical clocks
- used in absence of reliable physical time

1. Lamport Timestamps
	1. only manages casualty
	2. each event gets a logical counter
	3. does not take care of concurrency
2. Vector clocks



*handwritten quiz on linux commands* 

cores communicating amongst each other --> parallel, not distributed

db on cloud is a data lake
data lake is not the scope of this course tho 
*gemini:*
A data lake is ==a centralized repository that stores vast amounts of raw data in its native format, including structured, semi-structured, and unstructured data, often using cloud-based object storage==. Unlike traditional [data warehouses](https://www.google.com/search?sca_esv=107875cc47e6417b&sxsrf=AE3TifPdH3T1EM9JkstNJ3Iukm4qENxzaA%3A1756885127716&q=data+warehouses&sa=X&ved=2ahUKEwjEn8uPi7yPAxV69wIHHaX9EmMQxccNegQIMhAB&mstk=AUtExfDJPu7daPs2T8HexlGIsPqO6mAuk-tgaBXNXLtqzG9nG_R5dRpAFnZ1jOgxgb-jFJyhRsgwp5r_8Y10OxTZttKH3r7Fdl_Fbxzlrkk1Zt7sq5qrryKZ9yZBbq03za5q_qrnt4GjemkG7qvBkL4zVN1d1txd38VB-Mjpp1tPFvorHcJ1JGgifKYm3BfyBPqP3FwbX5NOT2UgdYLiNgbzc5kl88p2jUE3_OWbXYlQ-0XTRfBDoMpgIyaLCTNl6JHq2wZE5XKuTtWY3uE6x-BN_lFn1OFfGL5S-7J33N_Ke91b--AcYtnbRRKH0RkGa4LPFA&csui=3), which require data to be structured and transformed before storage, data lakes offer schema-on-read flexibility, enabling various analytics, such as SQL-based queries, data science, and machine learning. They provide a cost-effective and scalable solution for organizations to manage diverse big data, transforming raw information into actionable insights.

- cleaning on data not done unless for analytics

lakehouse -> when lake and warehouse are combined

data warehouse has cleaned and structured data for analytics!
snowflake --> cloud dwh
bigquery --> google's