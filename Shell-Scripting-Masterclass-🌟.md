---

## Introduction

Shell scripting is the backbone of automation in Unix/Linux environments. This wiki is designed to teach **everything** you need to become a master of Shell scripting, from basics to advanced automation, in a structured, easy-to-follow way.

---

## Table of Contents

- [Introduction](#introduction)
- [Variables 📝](#variables-)
  - [Basics of Variables](#basics-of-variables)
  - [Types of Variables](#types-of-variables)
- [Conditionals 🧩](#conditionals-)
  - [if-else](#if-else)
  - [case Statement](#case-statement)
- [Loops 🔄](#loops-)
  - [for Loop](#for-loop)
  - [while Loop](#while-loop)
  - [until Loop](#until-loop)
- [Functions ⚙️](#functions-)
  - [Basic Functions](#basic-functions)
- [Arrays & Strings 📦](#arrays--strings-)
  - [Arrays](#arrays)
  - [String Operations](#string-operations)
- [Input/Output & Redirection 📥📤](#inputoutput--redirection-)
  - [Redirection](#redirection)
  - [Read Input](#read-input)
- [Automation & Cron Jobs ⏱️](#automation--cron-jobs-)
  - [Cron Jobs](#cron-jobs)
- [Error Handling & Debugging 🐞](#error-handling--debugging-)
  - [Debugging](#debugging)
- [Practical Scripts 💻](#practical-scripts-)
  - [Backup Script](#backup-script)
  - [System Info Script](#system-info-script)
  - [User Management Script](#user-management-script)
- [Best Practices & Strategy 🌟](#best-practices--strategy-)
  - [Learning Strategy](#learning-strategy)
- [Conclusion ✅](#conclusion-)

---

## Variables 📝

<details>
<summary>🔹 Basics of Variables</summary>

* Variables are **containers for data**.
* Syntax: `variable_name=value` (no spaces around `=`)
* Access: `$variable_name`

```bash
name="Mahesh"
echo "Hello, $name"
```

* **Read-only variables**: `readonly VAR` or `declare -r VAR`
* **Unsetting variables**: `unset VAR`

</details>

<details>
<summary>🔹 Types of Variables</summary>

* **Local Variables**: Exist within a script/function
* **Environment Variables**: Available to sub-processes (`export VAR=value`)
* **Special Variables**:

  * `$0` : script name
  * `$1..$9` : positional parameters
  * `$#` : number of arguments
  * `$@` : all arguments
  * `$?` : exit status of last command
  * `$$` : process ID of current shell
  * `$!` : PID of last background process

</details>

---

## Conditionals 🧩

<details>
<summary>🔹 if-else</summary>

```bash
#!/bin/bash
num=10
if [ $num -gt 5 ]; then
    echo "Number is greater than 5"
else
    echo "Number is 5 or less"
fi
```

* `[ ]` : POSIX test command
* `[[ ]]` : enhanced test with regex and pattern matching

</details>

<details>
<summary>🔹 case Statement</summary>

```bash
#!/bin/bash
fruit="apple"
case $fruit in
    "apple") echo "Red Fruit";;
    "banana") echo "Yellow Fruit";;
    *) echo "Unknown Fruit";;
esac
```

</details>

---

## Loops 🔄

<details>
<summary>🔹 for Loop</summary>

```bash
for i in 1 2 3 4 5; do
    echo "Number $i"
done
```

* C-style for loop:

```bash
for ((i=0; i<5; i++)); do
    echo $i
done
```

</details>

<details>
<summary>🔹 while Loop</summary>

```bash
count=1
while [ $count -le 5 ]; do
    echo $count
    ((count++))
done
```

</details>

<details>
<summary>🔹 until Loop</summary>

```bash
count=1
until [ $count -gt 5 ]; do
    echo $count
    ((count++))
done
```

</details>

---

## Functions ⚙️

<details>
<summary>🔹 Basic Functions</summary>

```bash
my_function() {
    echo "Hello World"
}

my_function
```

* **Return values**: use `return` or `echo`
* **Parameters**: `$1, $2...`

```bash
sum() {
    result=$(($1 + $2))
    echo $result
}

sum 5 10  # prints 15
```

</details>

---

## Arrays & Strings 📦

<details>
<summary>🔹 Arrays</summary>

```bash
arr=(one two three)
echo ${arr[0]}  # one
arr+=(four)
echo ${arr[@]}  # one two three four
```

</details>

<details>
<summary>🔹 String Operations</summary>

```bash
str="Hello World"
echo ${#str}   # length
echo ${str:6:5} # substring
```

</details>

---

## Input/Output & Redirection 📥📤

<details>
<summary>🔹 Redirection</summary>

* `>` : overwrite output to file
* `>>` : append output to file
* `<` : input from file
* `|` : pipe output to next command

```bash
ls > filelist.txt
cat filelist.txt | grep ".txt"
```

</details>

<details>
<summary>🔹 Read Input</summary>

```bash
read -p "Enter your name: " name
echo "Hello $name"
```

</details>

---

## Automation & Cron Jobs ⏱️

<details>
<summary>🔹 Cron Jobs</summary>

* Edit cron jobs: `crontab -e`
* Format: `* * * * * /path/to/script`

```bash
# Run backup.sh every day at 2 AM
0 2 * * * /home/user/backup.sh
```

</details>

---

## Error Handling & Debugging 🐞

<details>
<summary>🔹 Debugging</summary>

* Run script in debug mode: `bash -x script.sh`
* Stop on error: `set -e`
* Trap errors:

```bash
trap 'echo Error on line $LINENO' ERR
```

</details>

---

## Practical Scripts 💻

<details>
<summary>🔹 Backup Script</summary>

```bash
#!/bin/bash
# Daily Backup
src="/home/user/data"
dest="/home/user/backup"
date=$(date +%F)
mkdir -p $dest/$date
cp -r $src/* $dest/$date/
echo "Backup completed for $date"
```

</details>

<details>
<summary>🔹 System Info Script</summary>

```bash
#!/bin/bash
echo "CPU Info:"
lscpu
echo "Memory Info:"
free -h
echo "Disk Usage:"
df -h
```

</details>

<details>
<summary>🔹 User Management Script</summary>

```bash
#!/bin/bash
# Add new user
echo -n "Enter username: "
read username
sudo useradd $username
sudo passwd $username
echo "User $username added successfully"
```

</details>

---

## Best Practices & Strategy 🌟

<details>
<summary>🔹 Learning Strategy</summary>

1. **Start Small**: Write simple scripts to automate repetitive tasks.
2. **Understand Variables & Conditionals** before loops.
3. **Break Problems into Functions** for reusability.
4. **Practice Logging & Debugging** to catch errors early.
5. **Gradually Learn Automation**: cron jobs, backups, monitoring.
6. **Read Scripts from Others**: learn professional conventions.
7. **Document Everything**: Comments and README for scripts.

</details>

---

## Conclusion ✅

This wiki provides a **complete roadmap** to master shell scripting from scratch. By following examples, practicing scripts, and implementing automation, you can reach **top 0.1% proficiency**.

**Happy Scripting! 🚀**