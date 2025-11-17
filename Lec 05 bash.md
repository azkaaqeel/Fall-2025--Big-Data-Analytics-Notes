*8th Sept, 2025*


**GNU** stands for **“GNU’s Not Unix”** — a recursive acronym (the “G” stands for GNU itself).

It’s a **free software project** started in **1983 by Richard Stallman** with the goal of creating a complete operating system made entirely of **free and open-source software**.

Kernel
- core of OS (controller authority)
- allows communication between software and hardware 

#### History
1. **The GNU Project**

- Developed **core tools** like:
    
    - GNU Compiler Collection (**GCC**)
        
    - GNU Debugger (**GDB**)
        
    - GNU C Library (**glibc**)
        
    - Shell utilities (like `bash`)
        
- These tools, combined, form the **GNU operating system**.
    
- However, the GNU OS originally lacked a working kernel (their own kernel, **GNU Hurd**, never became mainstream).

2. **Linux Kernel created**
When **Linus Torvalds released the Linux kernel (1991)**, it was combined with the GNU tools to form a complete operating system.

That’s why the system most people call **“Linux”** is more accurately **“GNU/Linux”**:

- **Linux** = the kernel (manages hardware, memory, processes).
    
- **GNU** = the tools and libraries (everything users and developers interact with).

*a cultural difference, bahar people are open minded and more open to collaborations unlike here in pak where we wanna prove ourselves individually.*


3. **1992–1994: GNU + Linux Combine**

- The **GNU Project** already had compilers, libraries, and tools, but no kernel.
    
- Linux (the kernel) filled that gap.
    
- Together, they formed a complete free operating system: **GNU/Linux**.
    
- Developers worldwide started improving it quickly.
    
- In 1994, **Linux 1.0** was officially released.

- **1991 onwards
    
    - The Internet first became publicly accessible for widespread use.
    - IBM, HP, Dell adopted linux as servers
    - Lamp stack projects started: A LAMP stack is ==a popular, free, and open-source software bundle used for building dynamic websites and web applications==, consisting of four components: Linux (an operating system), Apache (a web server), MySQL (a database), and PHP, Perl, or Python (a programming language). This stack works by using Linux as the foundation, Apache to handle web requests, MySQL to store website data, and the chosen programming language to process dynamic content and deliver the final web page to the user.
    - linux is lightweight hence adopted


### Architecture

![](../attachments/Pasted%20image%2020250908115421.png)
- everything is a file in linux, be it process or page in memory
- SCI ie system call interface is used to take user space calls to kernel level, can use different protocols (tcp/ip). SCI links user and kernel space.
- Kernel layer runs in privileged mode.
- system libraries
	- e.g glibc, *gemini:* libc, ==short for the GNU C Library==, is the standard C library for the GNU operating system and is used by most Linux distributions, providing essential functions like `printf` and `malloc`. It acts as an interface between user applications and the operating system's kernel, offering a consistent way to handle resources such as file I/O, memory, and networking. glibc ensures that applications can run across different Linux systems without modification by providing standardized functions


### 5 major tasks of kernel

1. Process Management
	1. creates, schedules etc
	2. multitasking
	3. Tools: ps, top, kill.
	4. yk all this, refer to OS
2. Memory management
	1. allocation
	2. virtual memory, paging, swapping
	3. caches
3. File System management
	1. organized everything as hierarchical structure
	2. inodes for metadata
	3. multiple file systems
4. Device Management
	1. device drivers to control hardware
	2. devices rep in /dev files
5. Networking
	1. using tcp/ip
	2. firewall mechanisms


### Virtual File System (VFS)

- Provides a common API for all file systems.
- Abstract functions like open(), close(), read(), write().
- File system-specific modules implement these at a lower level.
- Over 50 supported file systems (found under ./linux/fs).
##### Summary of Caches

- **CPU Caches (L1, L2, L3):**  
    Tiny, very fast memory **inside the CPU**. They keep copies of data/instructions so the CPU doesn’t wait on slower RAM.
    
- **RAM Cache (Page Cache / Disk Cache):**  
    A portion of system RAM used by the **operating system** to temporarily store files and disk data. Makes reading/writing to storage much faster.
    
- **Disk/SSD Cache:**  
    A small buffer inside your hard drive/SSD that speeds up transfers.
    
- **Other Caches (GPU, TLB, software):**  
    Specialized caches for graphics, memory address translation, or specific apps.
- **Memcached**
	 Memcached is an open-source, high-performance caching system that stores data in RAM to make applications faster and reduce database load. Instead of querying the database repeatedly for the same information, applications can quickly fetch results from Memcached, which acts like a temporary memory layer. It’s lightweight, distributed, and widely used in web apps to speed up things like user sessions, search results, and product details.

Here’s a clean, exam-style summary of the **Linux file system structure** and the **default directories** under the root (`/`) directory.

---

## **Linux File System**

- **Type:** Hierarchical (tree structure)
    
- **Top level:** Root directory `/`
    
- Everything — files, devices, processes — is represented as a **file** under `/`

## **Default Directories under `/`**

|Directory|Description|
|---|---|
|`/`|Root directory — top of the entire Linux file system tree.|
|`/bin`|Essential user binaries (commands like `ls`, `cp`, `mv`, `cat`, `bash`). Needed for all users and single-user mode.|
|`/sbin`|System binaries (for system admin tasks, e.g. `ifconfig`, `reboot`, `mkfs`).|
|`/boot`|Bootloader files — kernel (`vmlinuz`), initrd images, GRUB configs.|
|`/dev`|Device files (virtual files representing hardware: `/dev/sda`, `/dev/null`, etc.).|
|`/etc`|System-wide configuration files (network, services, user accounts, etc.). No binaries here.|
|`/home`|Home directories for normal users (`/home/azka`, `/home/student`, etc.).|
|`/lib`, `/lib64`|Shared libraries required by binaries in `/bin` and `/sbin`.|
|`/media`|Mount point for removable media (USB drives, CDs).|
|`/mnt`|Temporary mount point for manually mounted filesystems.|
|`/opt`|Optional or third-party application software (e.g. `/opt/google/chrome`).|
|`/proc`|Virtual filesystem with process and kernel info (e.g. `/proc/cpuinfo`, `/proc/meminfo`).|
|`/root`|Home directory of the root (administrator) user.|
|`/run`|Runtime data (e.g., PID files, sockets) since last boot.|
|`/srv`|Data for services (like web or FTP servers).|
|`/sys`|Virtual filesystem for kernel info about devices, drivers, etc.|
|`/tmp`|Temporary files (auto-deleted on reboot).|
|`/usr`|User programs and data (second hierarchy). Contains subdirs:|

- `/usr/bin`: non-essential user binaries
    
- `/usr/sbin`: non-essential system binaries
    
- `/usr/lib`: libraries for `/usr/bin` and `/usr/sbin`
    
- `/usr/share`: shared read-only data like docs, icons, man pages |  
    | `/var` | Variable data — logs, mail, print spool, caches, databases (`/var/log`, `/var/tmp`). |
    

---

### **Mnemonic to recall main dirs**

> **“Ben Said Every Big Dog Has Lovely Meals Mostly On Plate.”**  
> `/bin`, `/sbin`, `/etc`, `/boot`, `/dev`, `/home`, `/lib`, `/media`, `/mnt`, `/opt`, `/proc`  
> (you can tweak as per your memory preference)

---

### **Key Concepts**

- **Everything is under `/`**
    
- **Absolute paths** start from `/` (e.g., `/home/user/file.txt`)
    
- **Relative paths** are from current directory (`./file.txt`, `../dir/`)
    
- System-critical directories: `/bin`, `/sbin`, `/lib`, `/etc`, `/boot`
    
- User data directories: `/home`, `/tmp`, `/var`, `/usr`, `/opt`
    


Refer to slides for types of user, their scopes, groups etc :)

- octal rep you should know
### File Ownership and Permissions

Each file has:

- Owner (User) – creator.
- Group – associated group.

#### Permission Types

- Read (r) – view content.
- Write (w) – modify or delete.
- Execute (x) – run or enter (for directories).

#### Permission Categories

- Owner, Group, Others.

Example: -rwxr-xr--

- Owner: rwx
- Group: r-x
- Others: r--

#### Numeric Representation

- r=4, w=2, x=1.
- Example: rwxr-xr–x = 755. ~ Owner ke paas permissions, group ke paas permission, others ke paas permission. 
- Common:

- 777 → full access.
- 755 → owner full, others read+execute.
- 644 → owner read+write, others read.

#### Special Permissions

- SUID: Run as file owner (e.g., /usr/bin/passwd).
- SGID: Run as a group or inherit group in directories.
- Sticky Bit: In shared directories, users delete only their files (e.g., /tmp).


# Setup:

- Create a network
    
- Pull images
    
- Start several containers
    
- Expose ports and mount volumes
    

Instead of typing all those commands manually, you can automate them with a **Bash script** (`.sh` file).

---

## **The Script**

```bash
#!/bin/bash
# Start Hadoop master and worker nodes

docker network create hadoop-net

docker run -d --name namenode --net hadoop-net -p 9870:9870 hadoop-namenode
docker run -d --name datanode1 --net hadoop-net hadoop-datanode
docker run -d --name datanode2 --net hadoop-net hadoop-datanode
```

---

### **Line-by-Line Explanation**

#### `#!/bin/bash`

- **Shebang** line — tells the system to execute this script using the Bash shell.
    
- Every Linux script starts with this to specify which interpreter to use.
    

---

#### `# Start Hadoop master and worker nodes`

- A **comment** (ignored by Bash).
    
- Helps document what the script does.
    

---

#### `docker network create hadoop-net`

- Creates a **custom Docker network** named `hadoop-net`.
    
- This lets containers communicate with each other by **container name** (like `namenode`, `datanode1`, etc.) instead of IP addresses.
    
- Important for Hadoop, since the NameNode and DataNodes must talk to each other.
    

---

#### `docker run -d --name namenode --net hadoop-net -p 9870:9870 hadoop-namenode`

- Starts a container for the **Hadoop NameNode** (the master node).
    
- `-d` → run in detached mode (background).
    
- `--name namenode` → gives the container a readable name.
    
- `--net hadoop-net` → connects it to the custom network so it can talk to DataNodes.
    
- `-p 9870:9870` → maps NameNode’s web UI port (9870) from container → host.
    
- `hadoop-namenode` → the image name (must exist locally or be pulled automatically).
    

---

#### `docker run -d --name datanode1 --net hadoop-net hadoop-datanode`

#### `docker run -d --name datanode2 --net hadoop-net hadoop-datanode`

- These two lines start **two DataNode containers**.
    
- Both connect to the same `hadoop-net` network, allowing them to register with the NameNode.
    
- Each runs from the same base image `hadoop-datanode`.
    

---

## **What This Achieves**

After running the script:

- A virtual Hadoop cluster is up and running.
    
- `namenode`, `datanode1`, and `datanode2` are running as separate Docker containers.
    
- They’re connected on the same private Docker network (`hadoop-net`).
    
- The NameNode web UI is accessible at `http://localhost:9870`.
    

---

## **Benefits**

|Without Script|With Script|
|---|---|
|Type 10+ Docker commands manually|One click (`./start-hadoop.sh`)|
|Prone to typos|Repeatable and error-free|
|Harder to modify|Easy to version control and share|
|Setup takes time|Setup is automated|

---

### **To Run It**

1. Save as `start-hadoop.sh`
    
2. Make executable:
    
    ```bash
    chmod +x start-hadoop.sh
    ```
    
3. Run it:
    
    ```bash
    ./start-hadoop.sh
    ```
    


## **Data Ingestion**

Goal → Move a dataset (like `dataset.csv`) from your **host machine** into the **Hadoop cluster (inside Docker containers)** and load it into **HDFS** automatically.

`docker cp dataset.csv namenode:/tmp/`

- `docker cp` → copies files **from host → container**.
    
- Here, it copies `dataset.csv` into the `namenode` container’s `/tmp` directory.
    

`docker exec namenode hdfs dfs -put /tmp/dataset.csv /input/`

- `docker exec` → runs a command _inside_ the container.
    
- It runs the Hadoop command:
    
    - `hdfs dfs -put` → uploads a file from local FS (container) to **HDFS**.
        
    - `/tmp/dataset.csv` → source file inside the container.
        
    - `/input/` → destination directory inside HDFS.
        
- So now the dataset is available inside Hadoop’s file system for processing.
    

---

## **Job Submission**

Goal → Run a Hadoop job (like MapReduce or Spark) inside the container.

`docker exec namenode hadoop jar /opt/hadoop/share/hadoop/mapreduce/hadoopmapreduce-examples-*.jar wordcount /input /output`

- Runs the Hadoop **MapReduce WordCount example** inside the `namenode` container.
    
- `hadoop jar` → runs a Hadoop job packaged as a `.jar` file.
    
- `/opt/hadoop/share/hadoop/mapreduce/hadoopmapreduce-examples-*.jar` → built-in example JAR file that contains sample jobs (like wordcount).
    
- `wordcount` → job name.
    
- `/input` → directory in HDFS to read data from.
    
- `/output` → directory in HDFS to store job results.
    
- This command counts the frequency of each word in your uploaded dataset and writes results to `/output`.
    

---

## **Monitoring & Logging**

Goal → Check if containers (Hadoop nodes) are running properly and view their logs.

`for c in namenode datanode1 datanode2; do  echo "---- Logs for $c ----"  docker logs --tail 5 $c done`

- A simple **for loop** in Bash:
    
    - Loops through the three containers (`namenode`, `datanode1`, `datanode2`).
        
    - Prints a header for each container.
        
    - `docker logs --tail 5 $c` → shows the **last 5 lines** of each container’s logs.
        
- Helps quickly check if containers are healthy or if any crashed.
    

---

## **Automation of Experiments**

Goal → Automate running the same job for multiple dataset sizes or configurations.

`for size in 1GB 2GB 5GB; do  echo "Running wordcount for dataset $size"  docker exec namenode hdfs dfs -put /datasets/$size.txt /input/  docker exec namenode hadoop jar /opt/hadoop/share/hadoop/mapreduce/hadoopmapreduce-examples-*.jar wordcount /input /output_$size done`

- Loops over dataset sizes (`1GB`, `2GB`, `5GB`).
    
- For each size:
    
    - Uploads the dataset file (`$size.txt`) into HDFS `/input/`.
        
    - Runs the **wordcount** MapReduce job.
        
    - Stores output in a new HDFS directory `/output_1GB`, `/output_2GB`, `/output_5GB`.
        
- This automates repeated experiments — no need to type commands each time.
    

---

## **Cluster Management**

Goal → Stop and remove all containers and network after finishing work.

`docker stop $(docker ps -q) docker rm $(docker ps -aq) docker network rm hadoop-net`

- `docker ps -q` → lists running container IDs.  
    → `docker stop $(...)` stops all of them.
    
- `docker ps -aq` → lists all container IDs (running or stopped).  
    → `docker rm $(...)` deletes them.
    
- `docker network rm hadoop-net` → removes the custom Docker network used for the cluster.
    

So this cleans up your whole Hadoop lab environment in one go.

---

## **Integration with Cron**

Goal → Schedule jobs (like Hive queries or Hadoop jobs) to run automatically at specific times (e.g., every night at 2 AM).

- Cron = Linux’s built-in **job scheduler**.
    
- You can set up a cron job **inside a container** (or on host) to run commands on schedule.
    

**Example:**

> Run a Hive query every night at 2 AM inside the namenode container.

This teaches **automation + scheduling** concepts in distributed systems — how to make jobs repeat without manual triggering.

---

### **Summary**

| Section                       | Purpose                                 | Key Commands                                    |
| ----------------------------- | --------------------------------------- | ----------------------------------------------- |
| **Data Ingestion**            | Move data from host → HDFS              | `docker cp`, `hdfs dfs -put`                    |
| **Job Submission**            | Run Hadoop jobs (MapReduce, Spark)      | `docker exec hadoop jar ...`                    |
| **Monitoring & Logging**      | Check container status and logs         | `docker logs`, Bash loop                        |
| **Automation of Experiments** | Repeat jobs with different data/configs | `for` loop with `hadoop jar`                    |
| **Cluster Management**        | Stop, remove, cleanup                   | `docker stop`, `docker rm`, `docker network rm` |
| **Integration with Cron**     | Schedule jobs automatically             | `cron` (time-based automation)                  |

#### Variables

name="Alpine"

echo "Welcome to $name Docker!"

#### Arithmetic

a=5; b=10

sum=$((a + b))

echo "Sum: $sum"

#### Conditional (if-else)

num=10

if [ "$num" -gt 5 ]; then

  echo "$num is greater than 5"

else

  echo "$num is less or equal"

fi

#### Loops

for i in {1..5}; do echo "Iteration $i"; done

count=1

while [ $count -le 5 ]; do

  echo "Count: $count"

  count=$((count+1))

done

#### Functions

greet() { echo "Hello, $1!"; }

greet "User"

#### Reading Input

read -p "Enter your name: " name

echo "Hello, $name!"

#### File and Directory Operations

mkdir -p /tmp/mydir

echo "Created directory."

cp file.txt /tmp/

rm -f file.txt

#### Output Redirection

echo "Log Entry" > log.txt

echo "Another line" >> log.txt

> : Overwrite the content if the file exists. Else make the file and then likhdo jo bhi is se pehle line hai.

>> : Append the line to the file

< : Bring from the file

#### Menu Script

while true; do

  echo "1. List files"

  echo "2. Create directory"

  echo "3. Exit"

  read choice

  case $choice in

      1) ls ;;

      2) read dirname; mkdir -p "$dirname" ;;

      3) exit ;;

      *) echo "Invalid option" ;;

  esac

done

### 11. Advanced Bash Scripting Examples

- String Manipulation

str="Hello"

echo ${str^^} # Uppercase

echo ${str,,} # Lowercase

- Arrays

fruits=("apple" "banana" "cherry")

echo ${fruits[@]}

- Error Handling

set -e

cp source.txt dest.txt || { echo "Copy failed"; exit 1; }

- Backup

backup_dir="backup_$(date +%Y%m%d)"

mkdir -p "$backup_dir"

cp *.txt "$backup_dir"

- Network Scripts

curl -O http://example.com/file.txt

response=$(curl -s -o /dev/null -w "%{http_code}" http://example.com)

[ "$response" -eq 200 ] && echo "Site is up"

## **1. What `chmod` means**

- **Command:** `chmod` → _change mode_
    
- Used to modify **file permissions** in Linux.
    
- Each file has 3 sets of permissions:
    
    - **User (owner)**
        
    - **Group**
        
    - **Others**
        

---

## **2. Purpose here**

You’re using `chmod` to **make a script executable**, so you can run it directly (like a program).

---

## **3. Step-by-step walkthrough**

### **a) Create the script**

```bash
echo -e '#!/bin/bash\necho "Hello World"' > myscript.sh
```

- `echo -e` → prints text with special characters (`\n` = newline).
    
- The text:
    
    ```
    #!/bin/bash
    echo "Hello World"
    ```
    
    is written into a file named `myscript.sh`.
    

Now you have a **Bash script** that prints _Hello World_.

---

### **b) Check permissions**

```bash
ls -l myscript.sh
```

Example output:

```
-rw-r--r-- 1 user group 24 Sep 10 08:20 myscript.sh
```

Breakdown of `-rw-r--r--`:

|Symbol|Meaning|
|---|---|
|`-`|regular file|
|`rw-`|owner can read/write|
|`r--`|group can read only|
|`r--`|others can read only|

So right now, it’s **not executable** (no `x`).

---

### **c) Make it executable**

```bash
chmod +x myscript.sh
```

- `+x` → adds **execute permission** for all (user, group, others).
    

Now check again:

```
-rwxr-xr-x 1 user group 24 Sep 10 08:20 myscript.sh
```

Breakdown:

|Symbol|Meaning|
|---|---|
|`rwx`|owner can read, write, execute|
|`r-x`|group can read, execute|
|`r-x`|others can read, execute|

Now it’s runnable as a program.

---

### **d) Run the script**

```bash
./myscript.sh
```

Output:

```
Hello World
```

Explanation:

- `./` means “run from current directory.”
    
- `#!/bin/bash` at the top tells the system to use the Bash interpreter.
    

---

## **In short**

|Command|Purpose|
|---|---|
|`chmod`|change file permissions|
|`+x`|add execute permission|
|`ls -l`|check file permissions|
|`./filename`|execute script in current directory|

---

### **Summary**

You wrote a simple Bash script → checked its permissions → made it executable using `chmod +x` → ran it with `./`.  
This is the basic workflow for creating and running your own shell scripts in Linux.