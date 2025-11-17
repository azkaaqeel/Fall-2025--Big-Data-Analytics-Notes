# **Bash Scripting Cheatsheet**

---

## **1. Script Basics**

`#!/bin/bash      # Shebang → tells system to use Bash # This is a comment  echo "Hello World"    # Print text to terminal`

**To run:**

`chmod +x script.sh    # make executable ./script.sh           # run script`

---

## **2. Variables**

`name="Azka"           # assign (no spaces) echo "Hello $name"    # use variable`

**Arithmetic:**

`a=5 b=3 echo $((a + b))       # => 8`

---

## **3. Input & Output**

`read -p "Enter your name: " user echo "Welcome, $user!"`

---

## **4. Conditions**

`if [ $a -gt 10 ]; then   echo "Greater" elif [ $a -eq 10 ]; then   echo "Equal" else   echo "Smaller" fi`

**Numeric operators:**

|Operator|Meaning|
|---|---|
|`-eq`|equal|
|`-ne`|not equal|
|`-gt`|greater than|
|`-lt`|less than|
|`-ge`|greater or equal|
|`-le`|less or equal|

**String operators:**

|Operator|Meaning|
|---|---|
|`=`|equal|
|`!=`|not equal|
|`-z`|empty string|
|`-n`|not empty|

---

## **5. Loops**

**For loop:**

`for i in 1 2 3; do   echo "Number $i" done`

**While loop:**

`count=1 while [ $count -le 3 ]; do   echo "Loop $count"   count=$((count + 1)) done`

**Until loop:**

`n=1 until [ $n -gt 3 ]; do   echo "n=$n"   ((n++)) done`

---

## **6. Functions**

`say_hello() {   echo "Hello $1" }  say_hello Azka`

**Argument references:**

|Symbol|Meaning|
|---|---|
|`$1`, `$2`, ...|function/script arguments|
|`$@`|all arguments|
|`$#`|number of arguments|
|`$0`|script name|

**Returning a value:**

`add() {   echo $(($1 + $2)) } sum=$(add 3 5) echo "Sum = $sum"`

---

## **7. File & Directory Commands**

|Command|Description|
|---|---|
|`ls`|list files|
|`pwd`|print current directory|
|`cd dir`|change directory|
|`mkdir dir`|create directory|
|`rm file`|remove file|
|`cp src dest`|copy file|
|`mv src dest`|move/rename|
|`touch file`|create empty file|
|`cat file`|show contents|
|`echo text > file`|write to file|
|`>>`|append to file|

---

## **8. Permissions**

`ls -l file.sh # -rw-r--r--   (no execute) chmod +x file.sh # -rwxr-xr-x   (now executable)`

**Meaning of flags:**

|Flag|Meaning|
|---|---|
|`r`|read|
|`w`|write|
|`x`|execute|

---

## **9. Common Built-ins**

|Command|Description|
|---|---|
|`echo`|print text|
|`read`|take input|
|`exit`|stop script|
|`date`|show current date/time|
|`whoami`|show current user|
|`hostname`|system name|
|`uptime`|system uptime|
|`df -h`|disk usage|
|`free -h`|memory usage|

---

## **10. Useful File Tests**

`[ -e file ]   # file exists [ -f file ]   # is regular file [ -d dir ]    # is directory [ -r file ]   # readable [ -w file ]   # writable [ -x file ]   # executable`

---

## **11. Command Substitution**

Run a command inside another:

`today=$(date) echo "Today is $today"`

---

## **12. Script Examples**

### Calculator

`read a; read op; read b case $op in   +) echo $((a + b));;   -) echo $((a - b));;   \*) echo $((a * b));;   /) echo $((a / b));; esac`

### Keyword Counter

`grep -o "word" file.txt | wc -l`

### Fibonacci

`a=0; b=1 while [ $a -le $1 ]; do   echo -n "$a "   fn=$((a + b)); a=$b; b=$fn done`

---

## **13. Loops with Files**

`for f in *.txt; do   echo "File: $f" done`

---

## **14. Debugging Tips**

`bash -x script.sh     # show commands as they run set -e                # exit on error set -u                # treat unset variables as errors`

---

## **15. Quick Syntax Reference**

| Feature    | Example                      | Meaning              |
| ---------- | ---------------------------- | -------------------- |
| Shebang    | `#!/bin/bash`                | Use Bash interpreter |
| Comments   | `# text`                     | ignored text         |
| Print      | `echo "text"`                | output text          |
| Read input | `read var`                   | store user input     |
| Arithmetic | `$((a + b))`                 | math                 |
| Condition  | `[ $a -eq $b ]`              | true/false test      |
| Loop       | `for i in ...; do ...; done` | repeat               |
| Function   | `f() { ... }`                | reusable code        |
| Execute    | `./file.sh`                  | run script           |
| Permission | `chmod +x file.sh`           | make executable      |