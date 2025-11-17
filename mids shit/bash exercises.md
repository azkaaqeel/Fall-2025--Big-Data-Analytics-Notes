
## 🧮 1. Scripting Calculator

```bash
#!/bin/bash
# Simple calculator using user input

echo "Enter first number:"
read a
echo "Enter operator (+ - * /):"
read op
echo "Enter second number:"
read b

# Perform calculation
case $op in
  +) result=$((a + b));;
  -) result=$((a - b));;
  \*) result=$((a * b));;
  /) result=$((a / b));;
  *) echo "Invalid operator"; exit 1;;
esac

echo "Result: $result"
```

**Explanation:**  
Reads two numbers and an operator, then uses a `case` to compute using arithmetic expansion `$(( ))`.

---

## 🧾 2. Validate User Input

```bash
#!/bin/bash
# Keep asking until the correct word "yes" is entered

while true; do
  read -p "Type 'yes' to continue: " ans
  if [[ "$ans" == "yes" ]]; then
    echo "Correct input!"
    break
  else
    echo "Try again..."
  fi
done
```

**Explanation:**  
Uses an infinite `while` loop to repeatedly ask until the condition is met.

---

## 🔍 3. Keyword Occurrence Counter

```bash
#!/bin/bash
# Count keyword occurrences in a text file

if [[ $# -ne 2 ]]; then
  echo "Usage: $0 filename keyword"
  exit 1
fi

file=$1
word=$2

count=$(grep -o "$word" "$file" | wc -l)
echo "The word '$word' occurred $count times in $file."
```

**Explanation:**  
`grep -o` prints each match on a new line → `wc -l` counts total occurrences.

---

## 🧮 4. Fibonacci Sequence Generator

```bash
#!/bin/bash
# Print Fibonacci numbers up to a given limit

read -p "Enter a limit: " n
a=0
b=1

echo "Fibonacci sequence up to $n:"
while [ $a -le $n ]; do
  echo -n "$a "
  fn=$((a + b))
  a=$b
  b=$fn
done
echo
```

**Explanation:**  
Loops until the next Fibonacci number exceeds the limit.

---

## 💻 5. Basic System Information

```bash
#!/bin/bash
# Display system information

echo "System Information:"
echo "--------------------"
echo "Hostname: $(hostname)"
echo "Uptime: $(uptime -p)"
echo "Kernel: $(uname -r)"
echo "Disk usage:"
df -h | head -n 5
echo "Memory usage:"
free -h
```

**Explanation:**  
Combines built-in commands for quick system overview.

---

## 🌐 6. Simple Web Scraper

```bash
#!/bin/bash
# Fetch webpage and extract all hyperlinks

read -p "Enter URL: " url
echo "Fetching $url ..."
curl -s "$url" | grep -Eo '(http|https)://[^"]+' > links.txt

echo "Extracted links:"
cat links.txt | head
```

**Explanation:**  
Uses `curl` to fetch HTML and `grep -Eo` to extract URLs.

---

## 📊 7. CSV → JSON Converter

```bash
#!/bin/bash
# Convert simple CSV (header + rows) to JSON array

if [[ $# -ne 1 ]]; then
  echo "Usage: $0 file.csv"
  exit 1
fi

file=$1
headers=($(head -1 "$file" | tr ',' ' '))

echo "["

tail -n +2 "$file" | while IFS=, read -r ${headers[*]}; do
  echo "  {"
  for ((i=0; i<${#headers[@]}; i++)); do
    key=${headers[$i]}
    val=$(echo ${!key})
    sep=","
    [[ $i -eq $((${#headers[@]} - 1)) ]] && sep=""
    echo "    \"$key\": \"$val\"$sep"
  done
  echo "  },"
done

echo "]"
```

**Explanation:**  
Reads the CSV header, splits by commas, prints each row as a JSON object.

---

# 🧠 Ubuntu-Specific Exercises

---

## 🧾 Log Analyzer

```bash
#!/bin/bash
# Analyze /var/log/syslog for top 5 error-producing services

grep "error" /var/log/syslog | awk '{print $5}' | sed 's/:\+$//' | sort | uniq -c | sort -nr | head -5 | awk '{print $2","$1}' > errors.csv

echo "Top 5 error-producing services saved to errors.csv"
```

**Explanation:**  
Extracts service names from log lines with “error”, counts occurrences, sorts, and saves top 5 in CSV format.

---

## 💾 Custom Backup System

```bash
#!/bin/bash
# Backup directory, skip large files

read -p "Enter directory to back up: " dir
date_str=$(date +%F)
backup_name="backup_${date_str}.tar.gz"

echo "Scanning $dir ..."

find "$dir" -type f -size +50M -printf "%p\n" > skipped_files.txt
tar --exclude-from=<(cat skipped_files.txt) -czf "$backup_name" "$dir"

echo "Backup created: $backup_name"
echo "Skipped files logged in skipped_files.txt"
du -h "$backup_name" | awk '{print "Backup size:", $1}'
```

**Explanation:**  
Finds >50 MB files, excludes them from tar, compresses the rest, logs skipped files, and reports backup size.

---

## 👤 User Management with Constraints

```bash
#!/bin/bash
# Create users from file and disable 'temp*' logins

while read -r user; do
  echo "Creating user: $user"
  useradd -m "$user"
  echo "ChangeMe123" | passwd --stdin "$user" 2>/dev/null || echo "$user:ChangeMe123" | chpasswd
  if [[ $user == temp* ]]; then
    usermod -L "$user"
    echo "Disabled login for $user"
  fi
done < users.txt
```

**Explanation:**  
Creates each user with home dir and password, disables accounts starting with “temp”.

---

## 🧩 Process Monitor

```bash
#!/bin/bash
# Monitor resource-heavy processes

declare -A count

while true; do
  ps -eo pid,comm,%cpu,%mem --sort=-%cpu | awk 'NR>1 {if($3>30 || $4>50) print $1,$2,$3,$4}' | while read pid name cpu mem; do
    echo "$(date): PID=$pid Name=$name CPU=$cpu MEM=$mem" >> alerts.log
    count[$pid]=$(( ${count[$pid]:-0} + 1 ))
    if [[ ${count[$pid]} -ge 3 ]]; then
      kill -9 $pid
      echo "$(date): Killed process $pid ($name)" >> alerts.log
      count[$pid]=0
    fi
  done
  sleep 5
done
```

**Explanation:**  
Checks every 5 s; logs high CPU/mem usage; kills any process appearing 3 times consecutively.

---

## ⚡ Parallel Download Manager

```bash
#!/bin/bash
# Download up to 3 URLs in parallel

mkdir -p downloads failed
cat urls.txt | xargs -n 1 -P 3 -I {} bash -c '
  url="{}"
  fname=$(basename "$url")
  if curl -fsSL "$url" -o "downloads/$fname"; then
    echo "Downloaded $fname"
  else
    echo "$url" >> failed/failed.txt
  fi
'
echo "Downloads complete. Failed URLs logged in failed/failed.txt"
```

**Explanation:**  
`xargs -P 3` runs up to 3 downloads simultaneously; logs failures separately.

---

## 📂 Customized `ls` Command

```bash
#!/bin/bash
# Custom ls with file details, sorted by size

dir=${1:-.}
echo "FileName,Size(KB),Owner,LastModified"

ls -l --block-size=1K "$dir" | awk 'NR>1 {print $9","$5","$3","$6" "$7" "$8}' | sort -t, -k2 -nr
```

**Explanation:**  
Lists file name, size (KB), owner, last modified time, then sorts by size descending.

---

Each of these scripts is **ready to run**:

1. Save as `name.sh`
    
2. Make executable → `chmod +x name.sh`
    
3. Run → `./name.sh`
    
