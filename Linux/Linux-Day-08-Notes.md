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

## 6. Practice Questions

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


## END OF DAY 08 – SED, CUT, AWK AND TASK SCHEDULING
