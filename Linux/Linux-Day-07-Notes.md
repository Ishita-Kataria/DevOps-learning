# DAY 07 – LINUX TEXT PROCESSING COMMANDS

## 1. What Is Text Processing?

Text processing means searching, selecting, changing, and displaying text from files.

Linux provides commands to work with text without opening a file in a text editor. These commands are useful for:

- Finding errors in log files.
- Searching for a particular word or line.
- Extracting selected columns from data.
- Replacing or deleting text.
- Processing large files quickly.

The main commands covered here are:

1. `grep` – search text.
2. Regular Expressions (Regex) – describe text patterns.
3. `sed` – edit or transform text.
4. `cut` – extract selected parts of each line.

---

## 2. grep – Search Text in Files

`grep` stands for **Global Regular Expression Print**.

It is a text-searching command. It searches a file or input line by line and displays the lines that match a given pattern.

### Why is grep useful?

Instead of opening a large file and manually searching for a word, we can use `grep` to find matching lines quickly.

For example, system log files may contain thousands of lines. To find lines containing the word `error`, use:

```bash
grep "error" system.log
```

### Basic syntax

```bash
grep [options] "pattern" filename
```

### Common grep options

| Option | Meaning |
|---|---|
| `-i` | Search without considering uppercase or lowercase. |
| `-c` | Display the number of matching lines. |
| `-r` | Search recursively inside files in a directory and its subdirectories. |
| `-n` | Display matching lines with their line numbers. |
| `-v` | Display lines that do not match the pattern. |
| `-w` | Match the complete word, not part of another word. |
| `-l` | Display only the names of files containing a match. |
| `-A 2` | Display two lines After each matching line. |
| `-B 2` | Display two lines Before each matching line. |
| `-C 2` | Display two lines before and two lines after each matching line. |
| `-E` | Use extended regular expressions. |

Examples:

```bash
grep -i "error" system.log
```
Finds `error`, `ERROR`, `Error`, etc.

```bash
grep -c "error" system.log
```
Counts the matching lines.

```bash
grep -r "error" /var/log
```
Searches recursively inside the directory.

```bash
grep -n "error" system.log
```
Shows matching lines with their line numbers.

```bash
grep -v "error" system.log
```
Shows lines that do not contain `error`.

```bash
grep -A 2 "error" system.log
```
Shows the matching line and the next two lines.

```bash
grep -B 2 "error" system.log
```
Shows the two lines before the matching line and the matching line.

```bash
grep -C 2 "error" system.log
```
Shows two lines before and two lines after the matching line.

---

## 3. Regular Expressions (Regex)

A **Regular Expression (Regex)** is a pattern used to describe the shape of text we want to search for.

It helps us search for a pattern instead of searching for only one exact word.

For example:

- `cat` searches for the exact text `cat`.
- `[0-9]` matches any one digit.
- `[A-Z]` matches any one uppercase English letter.

Regex is commonly used with commands such as `grep` and `sed`.

### Important Regex symbols

| Symbol | Meaning | Example |
|---|---|---|
| `.` | Matches any one character (except a newline). | `c.t` matches `cat`, `cut`, `cot`. |
| `*` | Matches the previous character or pattern zero or more times. | `ab*` matches `a`, `ab`, `abb`. |
| `.*` | Matches any sequence of characters, including an empty sequence. | `error.*` matches `error` followed by any text. |
| `+` | Matches the previous character or pattern one or more times. | `ab+` matches `ab`, `abb`, but not `a`. |
| `?` | Matches the previous character or pattern zero or one time. | `colou?r` matches `color` and `colour`. |
| `^` | Matches the beginning of a line. | `^error` matches lines starting with `error`. |
| `$` | Matches the end of a line. | `error$` matches lines ending with `error`. |
| `|` | Means OR: matches either pattern. | `cat|dog` matches `cat` or `dog`. |
| `()` | Groups parts of a pattern. | `(cat|dog)s` matches `cats` or `dogs`. |
| `[]` | Matches any one character from the given set. | `[abc]` matches `a`, `b`, or `c`. |
| `{}` | Specifies the number or range of repetitions. | `a{2,3}` matches `aa` or `aaa`. |

**Important:** In basic `grep`, some symbols such as `+`, `?`, `|`, `()` and `{}` need escaping to get their extended-regex meaning. The examples below use `grep -E`, which enables these extended symbols without escaping them.

### Character sets and ranges

```bash
grep -E "[0-9]" filename
```
Finds lines containing at least one digit.

```bash
grep -E "[A-Z]" filename
```
Finds lines containing an uppercase letter.

```bash
grep -E "[a-z]" filename
```
Finds lines containing a lowercase letter.

```bash
grep -E "[^0-9]" filename
```
Finds lines containing at least one character that is not a digit. Inside `[]`, `^` at the beginning means NOT.

### Practical Regex examples

**1. Find lines starting with `error`:**

```bash
grep -E "^error" filename
```

**2. Find lines ending with `error`:**

```bash
grep -E "error$" filename
```

**3. Find lines starting with `f` and ending with `t`:**

```bash
grep -E "^f.*t$" filename
```

Here:
- `^f` means the line must start with `f`.
- `.*` means any sequence of characters.
- `t$` means the line must end with `t`.

**4. Find one or more digits:**

```bash
grep -E "[0-9]+" filename
```

**5. Find `a` repeated exactly two or three times:**

```bash
grep -E "a{2,3}" filename
```

**6. Find either `error` or `warning`:**

```bash
grep -E "error|warning" filename
```

### Difference between `.` and `\.`

- `.` means any one character.
- `\.` means a literal full stop (dot).

For example:

```bash
grep -E "192.168.1.1" filename
```

The dots can match other characters too, because `.` is a special Regex symbol.

To search for the actual IP-like text with literal dots, use:

```bash
grep -E "192\.168\.1\.1" filename
```

A general pattern for four groups of digits separated by literal dots is:

```bash
grep -E "[0-9]{1,3}(\.[0-9]{1,3}){3}" filename
```

This finds text shaped like an IPv4 address, but it does not check whether each number is in the valid IP range.

---

## 4. sed – Stream Editor

`sed` stands for **Stream Editor**.

It reads text from a file or input, applies the requested operation, and displays the result. It is useful for making changes without opening a text editor, including when working with large files.

**Important:** By default, `sed` displays the modified output on the screen. It does not change the original file unless an in-place option such as `-i` is used.

### Basic syntax

```bash
sed 'operation' filename
```

### Common sed operations

| Operation | Meaning |
|---|---|
| `s` | Substitute (replace) text. |
| `d` | Delete selected lines from the output. |
| `p` | Print selected lines. |
| `i` | Insert text before the selected line. |
| `a` | Append text after the selected line. |

### Examples

Assume `file.txt` contains:

```text
Linux is useful.
Linux is powerful.
I am learning Linux.
```

**1. Replace the first occurrence of a word in each line:**

```bash
sed 's/Linux/Ubuntu/' file.txt
```

This displays the output with the first `Linux` on each line replaced by `Ubuntu`.

**2. Replace all occurrences in each line:**

```bash
sed 's/Linux/Ubuntu/g' file.txt
```

`g` means global replacement on each line.

**3. Delete a particular line:**

```bash
sed '2d' file.txt
```

Displays the file without line 2. The original file remains unchanged.

**4. Delete lines containing a particular word:**

```bash
sed '/Linux/d' file.txt
```

Displays the file without lines containing `Linux`.

**5. Print a particular line:**

```bash
sed -n '2p' file.txt
```

Displays only line 2. `-n` stops sed from automatically printing every line.

**6. Print a range of lines:**

```bash
sed -n '1,3p' file.txt
```

Displays lines 1 to 3.

**7. Insert text before line 2:**

```bash
sed '2i\This is a new line.' file.txt
```

**8. Append text after line 2:**

```bash
sed '2a\This is an added line.' file.txt
```

**9. Replace text directly in the original file:**

```bash
sed -i 's/Linux/Ubuntu/g' file.txt
```

`-i` edits the original file. Be careful when using it. On systems using GNU sed, you can create a backup with:

```bash
sed -i.bak 's/Linux/Ubuntu/g' file.txt
```

This keeps the original content in `file.txt.bak`.

---

## 5. cut – Extract Parts of a Line

`cut` is used to extract selected characters, fields, or columns from each line of a file.

It is especially useful when data is separated by a delimiter such as a comma, colon, or tab.

### Basic syntax

```bash
cut [options] filename
```

### Important cut options

| Option | Meaning |
|---|---|
| `-c` | Select character positions. |
| `-d` | Specify the delimiter (separator). |
| `-f` | Select fields (columns). |

### Examples

Assume `students.txt` contains:

```text
Alice:20:CSE
Bob:21:IT
Charlie:19:ECE
```

**1. Extract the first field:**

```bash
cut -d ':' -f 1 students.txt
```

Output:

```text
Alice
Bob
Charlie
```

**2. Extract the first and third fields:**

```bash
cut -d ':' -f 1,3 students.txt
```

Output:

```text
Alice:CSE
Bob:IT
Charlie:ECE
```

**3. Extract the second field:**

```bash
cut -d ':' -f 2 students.txt
```

**4. Extract characters 1 to 5:**

```bash
cut -c 1-5 students.txt
```

**5. Extract fields from a comma-separated file:**

```bash
cut -d ',' -f 1,2 data.csv
```

Here, comma is the delimiter and fields 1 and 2 are selected.

---

## 6. Difference Between grep, sed and cut

| Command | Main purpose | Example use |
|---|---|---|
| `grep` | Search for matching lines. | Find lines containing `error`. |
| `sed` | Transform or edit text streams. | Replace `Linux` with `Ubuntu`. |
| `cut` | Extract selected parts of each line. | Extract a name or column. |

---

## END OF DAY 07 – LINUX TEXT PROCESSING COMMANDS
