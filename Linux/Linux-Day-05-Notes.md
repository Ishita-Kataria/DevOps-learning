# DAY 05 – LINUX PROCESSES, MEMORY AND STORAGE

## Today's Topics
- Introduction to processes
- Process IDs and process information
- Process states
- System calls and process table
- Process creation using `fork()` and `exec()`
- Process-related commands
- Memory, storage, virtual memory and shared memory

---

## 1. What is a Process?

A **process** is a running instance of a program or script.

- A program is a file containing instructions.
- When we run that program, it becomes a process.

### Important Process Terms

| Term | Meaning |
|---|---|
| PID | Process ID – unique ID of a process. |
| PPID | Parent Process ID – ID of the process that created it. |
| UID | User ID – identifies the user who owns/runs the process. |
| State | Current condition of the process, such as running or sleeping. |
| Priority | Indicates how the scheduler should prioritize the process. |

- **Parent process:** A process that creates another process.
- **Child process:** A process created by another process.

For example, a shell can create a child process when we run a command such as `ls`.

---

## 2. Process States in Linux

A process changes its state during execution.

| State | Meaning |
|---|---|
| `R` – Running/Runnable | The process is currently running or is ready to run and waiting for CPU time. |
| `S` – Interruptible Sleep | The process is waiting for an event. It can be interrupted by signals. |
| `D` – Uninterruptible Sleep | The process is usually waiting for an important I/O operation, such as disk I/O. It normally does not respond to signals until it leaves this state. |
| `T` – Stopped | The process has been stopped, usually by a signal, or is being traced/debugged. |
| `Z` – Zombie | The process has finished, but its parent has not yet collected its exit status. |

**Note:** A zombie process has completed execution. It is not actively running; a small process-table entry remains until the parent collects its exit status.

---

## 3. System Calls

A **system call** is a mechanism that allows a user-level process to request a service from the Linux kernel.

Why are system calls needed?
- Applications normally run in user mode.
- Some operations require special privileges, such as accessing files or creating processes.
- The kernel manages these protected operations.
- A process requests the required service through a system call.

Examples:
- `fork()` – creates a child process.
- `exec()` family – replaces the current process program with another program.
- `read()` – reads data.
- `write()` – writes data.
- `wait()` – allows a parent to collect a child's exit status.

---

## 4. Process Table

The **process table** is a kernel-maintained collection of information about processes.

It stores or helps track information such as:
- PID
- PPID
- Process state
- User information
- Scheduling information

When a process is created, the kernel creates and maintains its process information. When the process exits, its information is cleaned up. For a child process, the parent generally needs to collect its exit status using `wait()` or a related call; until then, it can remain as a zombie.

---

## 5. How is a Process Created? – `fork()` and `exec()`

A process can create a child process using the `fork()` system call.

### Step 1: `fork()`
- `fork()` creates a child process.
- The child starts as a copy of the parent process.
- The child gets a different PID.
- The parent and child continue as separate processes.

### Step 2: `exec()`

The child process can call an `exec()` function to replace its current program with a new program.

**Important:**
- `fork()` creates a child process.
- `exec()` does not create another process. It replaces the program running inside the calling process.

### Example: Running `ls` from a Shell

```text
          Shell (Parent Process)
                   |
                 fork()
                   |
          -------------------
          |                 |
     Parent Shell       Child Process
          |                 |
     waits for child       exec()
                            |
                           ls
                            |
                      ls completes
                            |
                       Child exits
                            |
              Parent collects exit status
                         using wait()
```

### What is a Zombie Process?

When a child process finishes, it may briefly become a zombie until its parent collects its exit status using `wait()` or `waitpid()`.

After the parent collects the exit status, the remaining process-table entry is removed.

---

## 6. Process-Related Commands

### 6.1 `$$` – Current Shell PID

The `$$` variable prints the PID of the current shell.

```bash
echo $$
```

### 6.2 `$PPID` – Parent Process ID

The `$PPID` variable prints the parent PID of the current shell.

```bash
echo $PPID
```

### 6.3 `ps` – Process Status

The `ps` command displays a snapshot of processes.

```bash
ps
```

It usually shows processes associated with the current terminal.

### 6.4 `ps aux` – Display More Processes

```bash
ps aux
```

This displays processes from different users, including processes that do not have a controlling terminal.

Common columns:

| Column | Meaning |
|---|---|
| USER | User running the process. |
| PID | Process ID. |
| %CPU | CPU usage. |
| %MEM | Memory usage. |
| VSZ | Virtual memory size. |
| RSS | Resident memory currently in RAM. |
| STAT | Process state and additional status characters. |
| START | Process start time/date. |
| TIME | CPU time used. |
| COMMAND | Command that started the process. |

### 6.5 Understanding `STAT` Symbols

In the `STAT` column, you may see additional characters:

| Symbol | Meaning |
|---|---|
| `<` | High-priority process (negative nice value). |
| `N` | Low-priority process (positive nice value). |
| `L` | Pages are locked in memory. |
| `s` | Session leader. |
| `l` | Multi-threaded process. |
| `+` | Process is in the foreground process group. |

These symbols provide extra information about a process.

### 6.6 `pgrep` – Find a Process by Name

The `pgrep` command searches for processes by name and displays their PIDs.

```bash
pgrep firefox
```

This displays the PIDs of matching Firefox processes, if any are running.

### 6.7 `grep` – Search for Text

The `grep` command searches for matching text in input or files.

Example:

```bash
ps aux | grep firefox
```

This searches the process-list output for lines containing `firefox`.

### 6.8 Pipe `|`

A pipe sends the output of one command as the input of another command.

Syntax:

```bash
command1 | command2
```

Example:

```bash
ps aux | grep firefox
```

Here:
- `ps aux` displays process information.
- `|` sends that output to the next command.
- `grep firefox` searches the output for `firefox`.

### 6.9 `strace` – Trace System Calls

The `strace` command traces system calls and signals made by a program.

```bash
strace ls
```

It shows system calls made while `ls` runs, such as calls related to opening and reading directories.

**Remember:** A program makes many system calls internally. `strace` helps us observe them.

---

## 7. Memory and Storage

### Difference Between Memory and Storage

| Memory (RAM) | Storage (HDD/SSD) |
|---|---|
| Temporary working area of the computer. | Long-term place to store files and programs. |
| Usually faster. | Usually slower than RAM. |
| Volatile – data is generally lost when power is turned off. | Non-volatile – data remains after power is turned off. |
| Holds programs and data currently being used. | Holds the operating system, applications and saved files. |

### How Does a Program Run?

A simplified flow is:

```text
Program stored on SSD/HDD
          |
          v
Loaded into RAM
          |
          v
CPU executes instructions
          |
          v
Program runs as a process
```

**Why does a program not run directly from storage?**

The CPU needs instructions and data to be available in memory for execution. RAM provides fast access to the working data and instructions. Storage keeps programs and files for long-term use.

---

## 8. Virtual Memory

**Virtual memory** is a memory-management technique that gives each process its own virtual address space.

In simple words:
- A process works with virtual addresses.
- The operating system and hardware translate virtual addresses to physical memory addresses.
- Not all of a process's virtual address space needs to be in RAM at the same time.
- Some memory contents may be kept in storage when needed, depending on the system's memory-management decisions.

**Remember:** Virtual memory is not simply extra physical RAM. It is an abstraction that provides each process with its own address space and helps the operating system manage memory.

---

## 9. Shared Memory

**Shared memory** is a memory area that can be accessed by multiple processes.

It is one way for processes to communicate with each other.

Example:
- Process A writes data into a shared memory area.
- Process B can read that data from the same shared memory area.

Shared memory can make communication between processes efficient because they access the same memory region.

---

## 10. `free` – Check System Memory

The `free` command displays information about used and available system memory.

```bash
free
```

### Human-Readable Output

```bash
free -h
```

The `-h` option displays memory sizes in human-readable units, such as MB or GB.

Common columns:

| Column | Meaning |
|---|---|
| total | Total memory. |
| used | Memory currently used. |
| free | Memory currently unused. |
| shared | Memory used mainly by shared memory. |
| buff/cache | Memory used by buffers and cache. |
| available | An estimate of memory available for starting new applications without swapping. |

**Note:** Linux uses otherwise unused RAM for caching to improve performance. Therefore, the `available` column is often more useful than looking only at `free`.

---

**END OF DAY 05 – LINUX PROCESSES, MEMORY AND STORAGE**
