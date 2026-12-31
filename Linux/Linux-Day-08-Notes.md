# DAY 08 – SED, CUT, AWK AND TASK SCHEDULING

## 1. sed – Stream Editor

`sed` stands for **Stream Editor**. It searches, replaces, inserts, and deletes text from a file or input stream.

By default, `sed` displays the changed output on the screen. It does not update the original file.

### Basic syntax

```bash
sed 'command' filename
```

### A. Replace text

Replace the first occurrence of `world` on each line:

```bash
sed 's/world/develops/' filename
```

Replace every occurrence on each line:

```bash
sed 's/world/develops/g' filename
```

- `s` = substitute (replace).
- `g` = replace all occurrences on each line.
- `i` = case-insensitive search.

Case-insensitive replacement:

```bash
sed 's/world/develops/gi' filename
```

Delete a word but keep the rest of the line:

```bash
sed 's/world//g' filename
```

Delete the complete line if it contains `deleted`:

```bash
sed '/deleted/d' filename
```

Replace the complete content of every line with `devops`:

```bash
sed 's/.*/devops/' filename
```

### B. Insert and append lines

Insert a line before line 2:

```bash
sed '2i\A new line inserted' filename
```

Append a line after line 2:

```bash
sed '2a\A new line added' filename
```

### C. Update the original file

Use `-i` to edit the original file directly:

```bash
sed -i 's/world/develops/g' filename
```

Be careful because this changes the file itself. To create a backup when using GNU sed:

```bash
sed -i.bak 's/world/develops/g' filename
```

This creates `filename.bak`.

---

## 2. cut – Extract Selected Columns

`cut` extracts selected fields or character positions from each line. It is useful when data is arranged in columns and separated by a delimiter.

**CSV** means Comma-Separated Values. Values in a CSV file are commonly separated by commas.

### Basic syntax

```bash
cut -d 'delimiter' -f field_number filename
```

- `-d` = specifies the delimiter (separator).
- `-f` = selects the field or column.
- `-c` = selects character positions.

### Example file: employees.txt

```text
Alice,HR,50000
Bob,IT,60000
Charlie,Sales,45000
```

Print only the department (second column):

```bash
cut -d ',' -f 2 employees.txt
```

Output:

```text
HR
IT
Sales
```

Print the first and third columns:

```bash
cut -d ',' -f 1,3 employees.txt
```

Output:

```text
Alice,50000
Bob,60000
Charlie,45000
```

Extract characters 1 to 5:

```bash
cut -c 1-5 employees.txt
```

### Using cut with a pipe

The pipe `|` sends the output of one command as input to another command.

Display departments other than HR:

```bash
cut -d ',' -f 2 employees.txt | grep -v '^HR$'
```

Replace the department value `HR` with `Not imp`:

```bash
cut -d ',' -f 2 employees.txt | sed 's/^HR$/Not imp/'
```

Output:

```text
Not imp
IT
Sales
```

---

## 3. awk – Text Processing Tool

`awk` is a powerful text-processing tool. It is commonly used to work with structured text, columns, conditions, comparisons, calculations, and reports.

### Basic syntax

```bash
awk 'pattern { action }' filename
```

- **Pattern:** A condition that decides which lines should be processed.
- **Action:** The operation to perform when the pattern matches.
- If the pattern is omitted, the action runs for every line.
- If the action is omitted, awk prints every line that matches the pattern.

By default, awk separates a line into fields using whitespace (spaces or tabs).

### Important awk variables

| Variable | Meaning |
|---|---|
| `$0` | The complete current line. |
| `$1` | The first field (column). |
| `$2` | The second field (column). |
| `$NF` | The last field in the current line. |
| `NF` | Number of fields in the current line. |
| `NR` | Current record number (usually the line number). |

### Example file: students.txt

```text
Alice CSE 85
Bob IT 78
Charlie ECE 92
David CSE 66
```

Print the complete line:

```bash
awk '{print $0}' students.txt
```

Print the first field:

```bash
awk '{print $1}' students.txt
```

Print the first and third fields:

```bash
awk '{print $1, $3}' students.txt
```

Print the last field:

```bash
awk '{print $NF}' students.txt
```

Print the number of fields in each line:

```bash
awk '{print NF}' students.txt
```

Print the line number and complete line:

```bash
awk '{print NR, $0}' students.txt
```

### A. Use a condition

Print lines where the department is CSE:

```bash
awk '$2 == "CSE" {print $0}' students.txt
```

Here, `$2` is the department field. The command prints lines where the second field equals `CSE`.

### B. Use if-else

```bash
awk '{if ($3 >= 80) print $1, "Pass"; else print $1, "Needs improvement"}' students.txt
```

This checks the third field (marks). If marks are 80 or above, it prints `Pass`; otherwise, it prints `Needs improvement`.

### C. Print the last character of each line

```bash
awk '{print substr($0, length($0), 1)}' students.txt
```

- `length($0)` gives the length of the complete line.
- `substr(text, start, length)` extracts part of a string.
- This extracts one character from the last position.

### D. Print the last line of a file

```bash
awk 'END {print}' students.txt
```

`END` runs after all input lines have been processed.

---

## 4. BEGIN and END in awk

`BEGIN` and `END` are special patterns in awk.

### BEGIN

- Runs once before awk starts processing input records.
- Useful for printing headings or initial information.

Example:

```bash
awk 'BEGIN {print "Student Report"} {print $1, $3}' students.txt
```

Output:

```text
Student Report
Alice 85
Bob 78
Charlie 92
David 66
```

### END

- Runs once after awk has processed all input records.
- Useful for printing totals, summaries, or the last line.

Example:

```bash
awk '{total += $3} END {print "Total marks:", total}' students.txt
```

This adds the marks from the third field and prints the total after processing all lines.

### BEGIN and END together

```bash
awk 'BEGIN {print "Student Marks"} {print $1, $3} END {print "Report completed"}' students.txt
```

- `BEGIN` prints the heading first.
- The main action processes each line.
- `END` prints the final message.

---

## 5. Difference Between sed, cut and awk

| Command | Main purpose | Example |
|---|---|---|
| `sed` | Replace, insert, or delete text. | Replace a word in a file. |
| `cut` | Extract selected columns or characters. | Print the second CSV column. |
| `awk` | Process fields, apply conditions, and perform calculations. | Print students who scored above 80. |

---

## 6. Task Scheduling in Linux

Task scheduling means arranging commands or tasks to run automatically at a particular time or repeatedly at fixed intervals.

It is useful for taking regular backups, running maintenance scripts, cleaning temporary files, and generating reports.

Linux commonly provides two scheduling commands: `at` and `cron`.

### A. at – Run a Task Once

The `at` command schedules a command to run once at a specified time.

Basic syntax:

```bash
at TIME
```

Example:

```bash
at 10:30 PM
```

After entering this command, type the command you want to schedule:

```bash
echo "Backup started" >> backup.log
```

Press `Ctrl + D` to finish and submit the job.

Other useful commands:

```bash
atq
```

Lists pending `at` jobs.

```bash
atrm JOB_ID
```

Removes a scheduled job using its job ID.

### B. cron – Run Tasks Repeatedly

`cron` schedules tasks that run repeatedly, such as every day, every hour, or every week.

A scheduled cron entry is called a **cron job**.

Edit the current user's crontab:

```bash
crontab -e
```

List scheduled cron jobs:

```bash
crontab -l
```

Remove the current user's crontab:

```bash
crontab -r
```

Be careful: `crontab -r` removes all cron entries for the current user.

### Cron syntax

```text
* * * * * command
```

The five time fields are:

| Position | Field | Meaning |
|---|---|---|
| 1 | Minute | 0–59 |
| 2 | Hour | 0–23 |
| 3 | Day of month | 1–31 |
| 4 | Month | 1–12 |
| 5 | Day of week | 0–7 (Sunday is 0 or 7) |

### Common cron examples

Run a command every day at 8:00 AM:

```bash
0 8 * * * /home/user/backup.sh
```

Run a command every minute:

```bash
* * * * * /home/user/task.sh
```

Run a command every 5 minutes:

```bash
*/5 * * * * /home/user/task.sh
```

Run a command every Sunday at 9:30 AM:

```bash
30 9 * * 0 /home/user/weekly-report.sh
```

Run a command at 6:00 PM every day:

```bash
0 18 * * * /home/user/daily-task.sh
```

In cron:
- `*` means every possible value in that field.
- `*/5` means every 5 units in that field.
- Use the full path to the script or command when possible.

### Difference between at and cron

| `at` | `cron` |
|---|---|
| Runs a task once. | Runs tasks repeatedly. |
| Used for one-time scheduling. | Used for recurring scheduling. |
| Example: Run a task at 10:30 PM today. | Example: Run a backup every day at 8 AM. |

---

## 7. Practice Questions

### Q1. Replace every occurrence of `Linux` with `DevOps` in a file.

```bash
sed 's/Linux/DevOps/g' filename
```

### Q2. Delete every line containing the word `error`.

```bash
sed '/error/d' filename
```

### Q3. Print only the second column of a comma-separated file.

```bash
cut -d ',' -f 2 filename
```

### Q4. Print the first and third fields using awk.

```bash
awk '{print $1, $3}' filename
```

### Q5. Print only lines where the third field is greater than 50.

```bash
awk '$3 > 50 {print $0}' filename
```

### Q6. Print the total number of fields in each line.

```bash
awk '{print NF}' filename
```

### Q7. Print the last line of a file.

```bash
awk 'END {print}' filename
```

### Q8. Schedule a task to run every day at 7 AM.

```bash
0 7 * * * /path/to/task.sh
```

### Q9. Schedule a task to run every 10 minutes.

```bash
*/10 * * * * /path/to/task.sh
```

### Q10. Which command lists the current user's cron jobs?

```bash
crontab -l
```

---

## END OF DAY 08 – SED, CUT, AWK AND TASK SCHEDULING
