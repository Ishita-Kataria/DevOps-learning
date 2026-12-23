

# LINUX BASICS – LECTURE 01

## 1. Why Linux Instead of Windows?

Linux is widely used in DevOps because:

1. Open Source: Its source code is freely available.
2. Powerful Commands: Provides powerful command-line tools.
3. **Server Usage:** Widely used in servers and cloud environments.
4. **Automation:** Supports automation using Shell Scripting.
5. **DevOps Tools:** Docker, Kubernetes, Jenkins and other DevOps tools commonly work with Linux.
6. **Stability:** Suitable for long-running server environments.

## 2. Terminal and Shell

**Terminal:** An interface where we enter commands and get output.

**Shell:** A command interpreter that understands user commands and executes them through the operating system.

**Types of Shell:**
- Bash (Bourne Again Shell)
- sh (Bourne Shell)
- ksh (Korn Shell)
- fish (Friendly Interactive Shell)
- zsh (Z Shell)

**Note:** Bash is one of the most commonly used shells in DevOps.

**CLI (Command Line Interface):** A way to interact with the operating system using text commands.

## 3. Understanding Linux Terminal Prompt

Example:

```bash
ubuntu@ip-172-31-9-218:~$
```

Breakdown:

- `ubuntu` = Username
- `ip-172-31-9-218` = Hostname
- `~` = Current directory (Home directory)
- `$` = Normal user prompt
- `#` = Root user prompt

**Important:**
- `$` indicates a normal user.
- `#` indicates the root user (administrator).

## 4. Basic Linux Commands

### A. Basic Information Commands

| Command | Description |

| `echo "Hello"` | Prints something on the terminal |
| `date` | Displays current date and time |
| `uptime` | Shows how long the system has been running |
| `whoami` | Displays current username |
| `hostname` | Displays system hostname |
| `clear` | Clears the terminal screen |
| `history` | Displays previously executed commands |
| `uname -a` | Displays system and kernel information |
| `uname -r` | Displays kernel version |

### B. Help Commands

| Command | Description |
|---|---|
| `man ls` | Displays detailed documentation of a command |
| `ls --help` | Displays short usage information |
| `help cd` | Displays help for shell built-in commands |

**Difference:**
- `man` = Detailed documentation.
- `--help` = Quick command reference.

### C. Directory Navigation Commands

| Command | Description |
|---|---|
| `pwd` | Prints current working directory |
| `ls` | Lists files and directories |
| `ls -l` | Displays detailed information (owner, permissions, size, etc.) |
| `ls -a` | Displays hidden files also |
| `ls -la` | Displays all files in long format |
| `cd folder` | Changes directory |
| `cd ..` | Moves to parent directory |
| `cd ~` | Moves to home directory |
| `cd /` | Moves to root directory |
| `cd -` | Returns to previous directory |

## 5. Important Linux Directories

| Directory | Description |
|---|---|
| `/` | Root directory; starting point of the filesystem |
| `/etc` | Contains system configuration files |
| `/etc/passwd` | Stores user account information |
| `/etc/shadow` | Stores password hashes and password-related information |
| `/var` | Stores frequently changing data |
| `/var/log` | Stores system and application log files |
| `/usr` | Contains applications, utilities and libraries |
| `/tmp` | Stores temporary files |
| `/home` | Contains home directories of normal users |
| `/root` | Home directory of root user |
| `/bin` | Contains essential user commands |
| `/sbin` | Contains system administration commands |
| `/boot` | Contains boot-related files |
| `/dev` | Contains device files |
| `/proc` | Contains process and kernel information |

**Note:** Linux uses a hierarchical file system starting from `/` (root directory).

## 6. Absolute Path vs Relative Path

**Absolute Path:**
- A complete path starting from `/` (root directory).
- It does not depend on the current location.

Example:
```bash
/home/ubuntu/Documents/file.txt
```

**Relative Path:**
- A path that starts from or is interpreted relative to the current directory.
- It does not start with `/`.

Example:
```bash
Documents/file.txt
```

### Important Path Symbols

| Symbol | Meaning |
|---|---|
| `.` | Current directory |
| `..` | Parent directory |
| `~` | Home directory |
| `/` | Root directory |

## 7. File and Directory Management Commands

### A. Creating Files and Directories

| Command | Description |
|---|---|
| `touch file.txt` | Creates an empty file if it does not exist |
| `mkdir folder` | Creates a directory |
| `mkdir -p a/b/c` | Creates nested directories |
| `rmdir folder` | Removes an empty directory |

### B. Copying, Moving and Deleting

| Command | Description |
|---|---|
| `cp file1 file2` | Copies file1 into file2 |
| `cp file.txt folder/` | Copies file into a directory |
| `mv file.txt folder/` | Moves a file |
| `mv old.txt new.txt` | Renames a file |
| `rm file.txt` | Removes a file |
| `rm -r folder` | Removes a directory and its contents |

### C. Reading Files

| Command | Description |
|---|---|
| `cat file.txt` | Displays file contents |
| `less file.txt` | Displays file contents page by page |
| `head file.txt` | Displays first 10 lines |
| `tail file.txt` | Displays last 10 lines |
| `tail -f file.txt` | Continuously monitors new file content |

## 8. Additional Important Commands

| Command | Description |
|---|---|
| `find . -name "file.txt"` | Searches for a file by name |
| `grep "error" file.txt` | Searches for a specific word |
| `wc -l file.txt` | Counts the number of lines |
| `file file.txt` | Identifies file type |
| `which python3` | Shows executable location |
| `who` | Displays logged-in users |
| `sort file.txt` | Sorts file contents |

## 9. Linux Architecture (Short Notes)

Linux architecture consists of the following layers:

1. **Hardware:** CPU, RAM, disk and other physical devices.
2. **Kernel:** Core of Linux; manages hardware and system resources.
3. **Shell:** Interprets user commands.
4. **Utilities and Applications:** Programs used by users.

**Kernel:** The core component of Linux that manages memory, processes, devices and filesystems.

**Linux Distribution:** A complete operating system built around the Linux kernel, such as Ubuntu, Debian and Fedora.

## 10. Root User and Sudo

**Root User:** The administrator account in Linux with complete system privileges.

**Sudo:** Allows an authorized user to execute commands with administrative privileges.

Example:
```bash
sudo apt update
```

**Important:** Avoid using root privileges unnecessarily.

## 11. Useful Keyboard Shortcuts

| Shortcut | Description |
|---|---|
| `Tab` | Auto-completes commands and filenames |
| `Ctrl + C` | Stops a running command |
| `Ctrl + L` | Clears the terminal |
| `Ctrl + R` | Searches command history |
| `Ctrl + A` | Moves cursor to beginning of line |
| `Ctrl + E` | Moves cursor to end of line |
| `Up Arrow` | Displays previous command |

## 12. Important Linux Concepts

- **Kernel Space:** Area where the kernel executes with privileged access.
- **User Space:** Area where normal applications execute.
- **Linux Distribution:** Complete Linux-based operating system.
- **Open Source:** Software whose source code is available for inspection and modification.
- **Shell Scripting:** Writing a series of commands in a script to automate tasks.

## 13. Practical Commands – Practice

```bash
# Check current directory
pwd

# Check current user
whoami

# Create a directory
mkdir DevOps

# Enter the directory
cd DevOps

# Create a file
touch notes.txt

# Write content into file
echo "Learning Linux" > notes.txt

# Display file content
cat notes.txt

# Create a copy
cp notes.txt backup.txt

# Rename a file
mv backup.txt oldnotes.txt

# List files
ls -la
```

**Important:** `>` overwrites existing file content, whereas `>>` appends new content.

## 14. Important Points to Remember

1. Linux uses forward slash `/` for directory paths.
2. Linux is case-sensitive (`File.txt` and `file.txt` are different).
3. Hidden files generally start with a dot (`.`).
4. `/` represents the root of the filesystem.
5. `~` represents the current user's home directory.
6. `sudo` provides administrative privileges for a command.
7. Always be careful while using `rm` and `rm -r`.

---

**END OF LECTURE 01 – INTRODUCTION TO LINUX**