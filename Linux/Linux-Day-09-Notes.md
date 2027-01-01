# DAY 09 – SORT, UNIQ, INPUT/OUTPUT AND TASK SCHEDULING

## 1. sort – Sort Lines in a File

The `sort` command arranges lines in a file. By default, it sorts alphabetically.

### Basic syntax

```bash
sort filename
```

Example file `names.txt`:

```text
Riya
Aman
Zoya
Karan
```

```bash
sort names.txt
```

Output: Aman, Karan, Riya, Zoya.

### Common options

| Option | Meaning |
|---|---|
| `-r` | Reverse order. |
| `-n` | Numeric sorting. |
| `-k` | Sort using a selected field/key. |
| `-t` | Specify the field delimiter. |
| `-u` | Keep only unique sorted lines. |
| `-f` | Ignore uppercase/lowercase differences. |

Reverse sorting:

```bash
sort -r names.txt
```

Numeric sorting (for a file containing numbers):

```bash
sort -n numbers.txt
```

Sort by the second field:

```bash
sort -k2 employees.txt
```

**Note:** `-k2` means sort using the second field, not start sorting from the second line.

For a comma-separated file `employees.csv`:

```text
Alice,HR,50000
Bob,IT,60000
Charlie,Sales,45000
```

Sort by the second field:

```bash
sort -t ',' -k2 employees.csv
```

Sort numerically by the third field (salary):

```bash
sort -t ',' -k3,3n employees.csv
```

Sort and remove duplicate lines:

```bash
sort -u names.txt
```

Save sorted output to another file:

```bash
sort names.txt > sorted_names.txt
```

`sort` does not change the original file unless output is redirected back to it.

---

## 2. uniq – Find and Remove Adjacent Duplicates

The `uniq` command removes, counts, or displays repeated adjacent lines.

**Important:** `uniq` normally checks only neighbouring duplicate lines. Use it with `sort` when duplicates may be anywhere in the file.

### Common options

| Option | Meaning |
|---|---|
| `-c` | Count occurrences of each adjacent line. |
| `-d` | Display only repeated lines. |
| `-u` | Display only lines that occur once. |
| `-i` | Ignore case differences. |

Examples:

```bash
sort names.txt | uniq
```

Sorts the file and displays each distinct line once.

```bash
sort names.txt | uniq -c
```

Counts each line.

```bash
sort names.txt | uniq -d
```

Displays only duplicate lines.

```bash
sort names.txt | uniq -u
```

Displays only lines that occur once.

### Difference between sort -u and uniq

- `sort -u` sorts lines and removes duplicates.
- `uniq` handles adjacent duplicates but does not sort the file by itself.

---

## 3. Standard Input, Output and Error

Linux commands use three standard data streams.

| Stream | Name | File descriptor | Meaning |
|---|---|---:|---|
| Standard input | `stdin` | 0 | Input given to a command. |
| Standard output | `stdout` | 1 | Normal output produced by a command. |
| Standard error | `stderr` | 2 | Error messages produced by a command. |

### Redirection operators

Send normal output to a file (overwrites existing content):

```bash
ls > files.txt
```

Append normal output to a file:

```bash
date >> log.txt
```

Take input from a file:

```bash
sort < names.txt
```

Send error messages to a file:

```bash
ls missing_directory 2> error.txt
```

Append error messages:

```bash
command 2>> error.txt
```

Send both normal output and errors to the same file:

```bash
command > output.txt 2>&1
```

### Here document (heredoc)

A here document provides multiple lines of input directly to a command using `<<` and an ending delimiter.

```bash
cat <<EOF
Hello
I am learning Linux.
This is a here document.
EOF
```

`cat` receives the text as standard input and displays it. The ending delimiter (`EOF`) must match the starting delimiter.

---

## 4. Practical Text-Processing Problems

These examples combine `grep`, `awk`, `sort`, `uniq`, `sed`, `cut`, and `du`.

### Q1. Which IP address caused the most HTTP 500 errors?

Assume `access.log` uses a common web-server log format, with the IP address in the first field and the status code in the expected position.

Print lines containing HTTP 500:

```bash
grep '" 500 ' access.log
```

Count errors by IP and sort from highest count:

```bash
grep '" 500 ' access.log | awk '{print $1}' | sort | uniq -c | sort -nr
```

Print only the IP with the highest count:

```bash
grep '" 500 ' access.log | awk '{print $1}' | sort | uniq -c | sort -nr | head -1
```

### Q2. Print only lines containing HTTP 500 errors

```bash
grep '" 500 ' access.log
```

### Q3. Which article was used the most?

Assume `articles.log` contains one article name or ID per line:

```bash
sort articles.log | uniq -c | sort -nr | head -1
```

This counts each article and displays the most frequently occurring one.

### Q4. Print names and salaries of Engineering employees only

Assume `employees.csv` contains:

```text
Name,Department,Salary
Alice,Engineering,95000
Bob,HR,60000
Charlie,Engineering,105000
David,Sales,70000
```

Command:

```bash
awk -F ',' 'NR > 1 && $2 == "Engineering" {print $1, $3}' employees.csv
```

`-F ','` sets comma as the field separator. `$1` is the name, `$2` the department, and `$3` the salary.

### Q5. Find Engineering employees earning above 90000

```bash
awk -F ',' 'NR > 1 && $2 == "Engineering" && $3 > 90000 {print $1, $3}' employees.csv
```

`&&` means AND: all conditions must be true.

### Q6. Count employees in each department

```bash
awk -F ',' 'NR > 1 {count[$2]++} END {for (dept in count) print dept, count[dept]}' employees.csv
```

`NR > 1` skips the header. `count[$2]++` increases the count for that department.

### Q7. Rename HR to People Ops and print only changed lines

Display the changed output without modifying the original file:

```bash
sed 's/,HR,/,People Ops,/' employees.csv
```

To edit the original file and then print lines containing the new department:

```bash
sed -i 's/,HR,/,People Ops,/g' employees.csv
grep ',People Ops,' employees.csv
```

### Q8. Find the largest directory on the server

Show sizes of directories in the current location:

```bash
du -sh */
```

Sort them by size, largest first:

```bash
du -sh */ | sort -hr
```

Inspect top-level directories under `/var`:

```bash
sudo du -sh /var/* 2>/dev/null | sort -hr | head
```

- `du -sh` displays a human-readable summary.
- `sort -hr` sorts human-readable sizes in reverse order.
- `head` displays the first results.
- `2>/dev/null` hides error messages such as permission errors.

---

## 5. Task Scheduling in Linux

Task scheduling arranges commands or scripts to run automatically at a particular time or repeatedly at fixed intervals.

Common uses include backups, maintenance scripts, cleaning temporary files, and generating reports.

Linux commonly uses `cron` for recurring tasks and `at` for one-time tasks.

### A. cron – Run Tasks Repeatedly

`cron` is a service that runs scheduled tasks. A scheduled task is called a **cron job**.

Edit the current user's crontab:

```bash
crontab -e
```

List current cron jobs:

```bash
crontab -l
```

Remove all cron jobs for the current user:

```bash
crontab -r
```

Be careful: `crontab -r` removes the current user's crontab.

### Cron format – Five fields

```text
* * * * * command
```

| Position | Field | Allowed values |
|---|---|---|
| 1 | Minute | 0–59 |
| 2 | Hour | 0–23 |
| 3 | Day of month | 1–31 |
| 4 | Month | 1–12 |
| 5 | Day of week | 0–7 (Sunday is 0 or 7) |

### Cron symbols

- `*` = every possible value in that field.
- `*/N` = every N units in that field.
- A number = run at that specific value.
- `1,3,5` = run at the listed values.
- `1-5` = run over a range of values.

### Common cron examples

Every minute of every hour, every day:

```text
* * * * * command
```

Every 15 minutes:

```text
*/15 * * * * command
```

Every day at 8:00 PM:

```text
0 20 * * * /home/user/backup.sh
```

Every day at 11:00 PM (daily backup):

```text
0 23 * * * /home/user/backup.sh
```

Every Sunday at 8:00 AM:

```text
0 8 * * 0 /home/user/weekly-report.sh
```

At minute 30 of every hour:

```text
30 * * * * command
```

At 9:15 AM on the first day of every month:

```text
15 9 1 * * command
```

### B. at – Schedule a One-Time Task

The `at` command schedules a task to run once at a specified time.

```bash
at 11:00 PM
```

Then enter the command:

```bash
/home/user/backup.sh
```

Press `Ctrl + D` to submit the job.

List pending `at` jobs:

```bash
atq
```

Remove a scheduled job:

```bash
atrm JOB_ID
```

### Difference between cron and at

| cron | at |
|---|---|
| Runs tasks repeatedly. | Runs a task once. |
| Used for daily, weekly, or regular schedules. | Used for a one-time schedule. |
| Example: Back up files every day at 11 PM. | Example: Run a backup once tonight at 11 PM. |

---

## 6. Practice Questions

1. What is the difference between `sort -u` and `uniq`?
2. Which command counts adjacent repeated lines?
3. How do you sort a comma-separated file by its third field numerically?
4. What are `stdin`, `stdout`, and `stderr`?
5. Which redirection operator sends error messages to a file?
6. Write a command to find the IP address responsible for the most HTTP 500 errors.
7. Write an awk command to display Engineering employees earning above 90000.
8. Write a cron expression to run a backup every day at 11 PM.
9. What is the difference between `cron` and `at`?

---

## END OF DAY 09 – SORT, UNIQ, INPUT/OUTPUT AND TASK SCHEDULING
