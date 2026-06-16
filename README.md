# Linux Interview Commands Guide

This repository contains commonly asked Linux commands in interviews along with syntax, usage, examples, and step-by-step explanations.

---

# Table of Contents

1. ls
2. pwd
3. cd
4. mkdir
5. rm
6. cp
7. mv
8. cat
9. grep
10. find
11. awk
12. sed
13. sort
14. cut
15. chmod
16. chown
17. ps
18. top
19. kill
20. df
21. du
22. tar
23. rsync
24. lsof
25. ss
26. curl
27. crontab

---

# 1. ls (List Files and Directories)

## Syntax

```bash
ls [options] [directory]
```

## Step-by-Step

### Step 1: Open Terminal

```bash
ls
```

Displays files and folders in the current directory.

### Step 2: Show Detailed Information

```bash
ls -l
```

Shows:

- Permissions
- Owner
- Size
- Date Modified

### Step 3: Show Hidden Files

```bash
ls -la
```

Shows all files including hidden files.

---

# 2. pwd (Print Working Directory)

## Syntax

```bash
pwd
```

## Example

```bash
pwd
```

Output:

```text
/home/user/Documents
```

Shows your current location in the file system.

---

# 3. cd (Change Directory)

## Syntax

```bash
cd directory_name
```

## Examples

Move into folder:

```bash
cd Documents
```

Go back one level:

```bash
cd ..
```

Go to home directory:

```bash
cd ~
```

---

# 4. mkdir (Create Directory)

## Syntax

```bash
mkdir folder_name
```

## Example

```bash
mkdir LinuxPractice
```

Verify:

```bash
ls
```

---

# 5. rm (Remove Files)

## Syntax

```bash
rm filename
```

## Example

Create file:

```bash
touch test.txt
```

Delete file:

```bash
rm test.txt
```

Delete directory:

```bash
rm -r folder_name
```

---

# 6. cp (Copy Files)

## Syntax

```bash
cp source destination
```

## Example

Create file:

```bash
touch file1.txt
```

Copy:

```bash
cp file1.txt backup.txt
```

Verify:

```bash
ls
```

---

# 7. mv (Move or Rename Files)

## Syntax

```bash
mv source destination
```

## Example

Rename file:

```bash
mv file1.txt file2.txt
```

Move file:

```bash
mv file2.txt Documents/
```

---

# 8. cat (Display File Content)

## Syntax

```bash
cat filename
```

## Example

Create file:

```bash
echo "Hello Linux" > test.txt
```

Display content:

```bash
cat test.txt
```

---

# 9. grep (Search Text)

## Syntax

```bash
grep "pattern" file
```

## Example

Create file:

```bash
cat > sample.txt
Linux
Java
Python
Linux Commands
```

Search:

```bash
grep "Linux" sample.txt
```

Output:

```text
Linux
Linux Commands
```

Ignore case:

```bash
grep -i linux sample.txt
```

---

# 10. find (Search Files)

## Syntax

```bash
find path condition
```

## Example

Find all text files:

```bash
find . -name "*.txt"
```

Find files larger than 10MB:

```bash
find . -size +10M
```

Find files modified in last 7 days:

```bash
find . -mtime -7
```

---

# 11. awk (Column Processing)

## Sample File

employees.txt

```text
101 John 25000
102 Alice 30000
103 Bob 28000
```

## Syntax

```bash
awk '{print $column}' file
```

## Example

Print IDs:

```bash
awk '{print $1}' employees.txt
```

Print Names:

```bash
awk '{print $2}' employees.txt
```

Print Salary:

```bash
awk '{print $3}' employees.txt
```

Calculate Total Salary:

```bash
awk '{sum+=$3} END {print sum}' employees.txt
```

---

# 12. sed (Text Replacement)

## Syntax

```bash
sed 's/old/new/g' file
```

## Example

```bash
sed 's/Linux/Ubuntu/g' file.txt
```

Delete lines containing error:

```bash
sed '/error/d' logfile.txt
```

---

# 13. sort

## Syntax

```bash
sort file
```

## Example

```bash
sort marks.txt
```

Descending:

```bash
sort -nr marks.txt
```

---

# 14. cut

## Syntax

```bash
cut -d'delimiter' -f field file
```

## Example

File:

```text
101:John:CS
102:Alice:IT
```

Command:

```bash
cut -d':' -f2 students.txt
```

Output:

```text
John
Alice
```

---

# 15. chmod (Change Permissions)

## Syntax

```bash
chmod permission file
```

## Example

Make script executable:

```bash
chmod 755 script.sh
```

Permission Breakdown:

```text
7 = Read + Write + Execute
5 = Read + Execute
5 = Read + Execute
```

---

# 16. chown (Change Ownership)

## Syntax

```bash
chown owner:group file
```

## Example

```bash
sudo chown ubuntu:ubuntu file.txt
```

Entire Folder:

```bash
sudo chown -R ubuntu:ubuntu project/
```

---

# 17. ps (Process Status)

## Syntax

```bash
ps aux
```

## Example

View Java Processes:

```bash
ps aux | grep java
```

---

# 18. top (System Monitoring)

## Syntax

```bash
top
```

Useful Keys:

```text
P → Sort by CPU
M → Sort by Memory
k → Kill Process
q → Quit
```

---

# 19. kill (Terminate Process)

## Step 1

Find PID:

```bash
ps aux | grep chrome
```

Output:

```text
user 5678 chrome
```

## Step 2

Kill Process:

```bash
kill 5678
```

Force Kill:

```bash
kill -9 5678
```

---

# 20. df (Disk Usage)

## Syntax

```bash
df -h
```

Example Output:

```text
Filesystem Size Used Avail Use%
/dev/sda1 100G 45G 55G 45%
```

---

# 21. du (Directory Usage)

## Syntax

```bash
du -sh folder
```

## Example

```bash
du -sh Downloads
```

Output:

```text
2.4G Downloads
```

---

# 22. tar (Archive Files)

## Create Archive

```bash
tar -cvf backup.tar project/
```

## Extract Archive

```bash
tar -xvf backup.tar
```

## Compressed Archive

```bash
tar -czvf backup.tar.gz project/
```

---

# 23. rsync (File Synchronization)

## Syntax

```bash
rsync -av source destination
```

## Example

```bash
rsync -av Documents/ Backup/
```

Remote Server:

```bash
rsync -av file.txt user@192.168.1.10:/home/user/
```

---

# 24. lsof (List Open Files)

## Syntax

```bash
lsof
```

Find Process Using Port:

```bash
lsof -i :8080
```

Output:

```text
java 2345 user TCP *:8080 (LISTEN)
```

---

# 25. ss (Socket Statistics)

## Syntax

```bash
ss -tuln
```

Shows:

- Open Ports
- Active Connections
- Listening Services

---

# 26. curl (API Testing)

## Syntax

```bash
curl URL
```

## Example

```bash
curl https://api.github.com
```

Download File:

```bash
curl -O https://example.com/file.zip
```

POST Request:

```bash
curl -X POST https://api.example.com/users
```

---

# 27. crontab (Task Scheduling)

## Open Cron Editor

```bash
crontab -e
```

Run Every Day at 2 AM:

```bash
0 2 * * * /home/user/backup.sh
```

Run Every 5 Minutes:

```bash
*/5 * * * * /home/user/script.sh
```

---

# Frequently Asked Interview Questions

### Find all Java files modified in last 7 days

```bash
find . -name "*.java" -mtime -7
```

### Find top 10 largest files

```bash
find / -type f -exec du -h {} + | sort -rh | head -10
```

### Count occurrences of a word

```bash
grep -o "error" logfile.txt | wc -l
```

### Show top memory-consuming processes

```bash
ps aux --sort=-%mem | head
```

### Find process using port 8080

```bash
lsof -i :8080
```

### Display first 10 lines

```bash
head file.txt
```

### Display last 10 lines

```bash
tail file.txt
```

### Monitor log file in real time

```bash
tail -f logfile.txt
```

---

# Interview Tips

1. Practice every command on a Linux VM.
2. Learn command options (`-l`, `-a`, `-r`, `-h`).
3. Understand piping (`|`) and redirection (`>`, `>>`).
4. Learn process management commands thoroughly.
5. Practice file permissions (`chmod`, `chown`) regularly.
6. Be comfortable with `grep`, `find`, `awk`, and `sed` because they are frequently asked in technical interviews.
