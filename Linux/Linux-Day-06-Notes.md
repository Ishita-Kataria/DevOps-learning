# DAY 06 – DISK USAGE, SIGNALS, PROCESS PRIORITY AND SYSTEMCTL

## Today's Topics
- Disk usage monitoring
- File systems and mounting
- Signals and common signals
- Foreground and background processes
- Process priority: PR and NI
- `systemd` and `systemctl`

---

## 1. Disk Usage Monitoring

Linux provides commands to check how much disk space is used and how much is available.

Two important commands are:
- `df` – Displays overall disk space usage of mounted file systems.
- `du` – Displays disk space used by specific files and directories.

### 1.1 `df` – Disk Free

The `df` command gives an overall picture of disk usage for mounted file systems.

```bash
df
```

Human-readable output:

```bash
df -h
```

The `-h` option displays sizes in human-readable units such as KB, MB and GB.

Common columns:

| Column | Meaning |
|---|---|
| Filesystem | Name of the file system or storage device. |
| Size | Total size. |
| Used | Space currently used. |
| Avail | Space available. |
| Use% | Percentage of space used. |
| Mounted on | Directory where the file system is mounted. |

### 1.2 `du` – Disk Usage

The `du` command displays the disk space used by a particular file or directory.

```bash
du Documents
```

The `-s` option displays only the total summary size:

```bash
du -s Documents
```

The `-sh` command displays only the total size in human-readable units:

```bash
du -sh Documents
```

- `-s` = Show only the total summary.
- `-h` = Show the size in human-readable units.

Example output:

```text
250M    Documents
```

This means the directory uses approximately 250 MB of disk space.

**Remember:**
- `df -h` = Overall disk space of mounted file systems.
- `du -sh directory` = Total size used by a particular directory.

---

## 2. File System

A **file system** is the method used by an operating system to store, organize and manage data on a storage device such as an HDD or SSD.

A file system defines:
- How files and directories are organized.
- How file names and locations are represented.
- How free and used space is tracked.
- How file information (metadata) is maintained.
- How data is stored and accessed.

### Common Linux File Systems

| File System | Basic Information |
|---|---|
| ext4 | A widely used Linux file system. |
| XFS | A high-performance file system, often used for large storage systems. |
| Btrfs | A modern Linux file system with features such as snapshots. |
| FAT32 | Commonly supported by many operating systems and devices. |
| NTFS | Commonly used by Windows. |

Different file systems have different features and trade-offs. We only need to know these common examples at this stage.

### What is Mounting?

**Mounting** means attaching a file system to a directory in the Linux directory tree so that its files can be accessed.

That directory is called a **mount point**.

Example:
- A USB drive has a file system.
- Linux mounts it at a directory.
- We can access the USB drive's files through that directory.

To see mounted file systems and their disk usage:

```bash
df -h
```

---

## 3. Signals in Linux

A **signal** is a notification sent to a process to inform it that a particular event has happened or that it should perform an action.

Signals are used by the operating system and users to communicate with processes.

When a process receives a signal, it may:
1. Perform the default action.
2. Handle the signal using a signal handler.
3. Ignore the signal, if that signal is allowed to be ignored.

Some signals, such as `SIGKILL` and `SIGSTOP`, cannot be caught or ignored.

### `kill` Command

The `kill` command sends a signal to a process. By default, it sends `SIGTERM`.

Syntax:

```bash
kill [signal] PID
```

Example:

```bash
kill 1234
```

This sends the default signal (`SIGTERM`) to process ID `1234`.

### Common Signals

| Signal | Number | Meaning |
|---|---:|---|
| `SIGTERM` | 15 | Requests a process to terminate gracefully. |
| `SIGKILL` | 9 | Forces immediate termination. The process cannot catch or ignore it. |
| `SIGHUP` | 1 | Traditionally sent when a terminal connection is closed; some services use it to reload configuration. |
| `SIGINT` | 2 | Interrupt signal, commonly sent when we press `Ctrl + C` in a terminal. |

### 3.1 SIGTERM

`SIGTERM` requests a process to stop. The process can perform cleanup work, save information, close files and exit normally. A process may handle or ignore `SIGTERM`.

```bash
kill -15 1234
```

### 3.2 SIGKILL

`SIGKILL` forces a process to terminate immediately.

- The process cannot catch it.
- The process cannot ignore it.
- The process does not get a chance to perform its own cleanup handler.

```bash
kill -9 1234
```

Use it only when a process does not stop through a normal termination request.

### 3.3 SIGHUP

`SIGHUP` has two common uses:

1. It was traditionally sent to a process when its terminal connection was closed.
2. Some services use it as a request to reload their configuration.

```bash
kill -HUP 1234
```

The exact action depends on how the program handles `SIGHUP`.

### 3.4 SIGINT – Ctrl + C

`SIGINT` is an interrupt signal. When a foreground command is running in a terminal, pressing `Ctrl + C` usually sends `SIGINT` to it.

Example:

```bash
sleep 100
```

This command waits for 100 seconds. While it is running, press `Ctrl + C`. The process normally receives `SIGINT` and stops.

**Remember:**
- `SIGTERM` = Request to terminate.
- `SIGKILL` = Force termination.
- `SIGHUP` = Terminal hangup or application-defined reload request.
- `SIGINT` = Interrupt, commonly Ctrl + C.

---

## 4. Foreground and Background Processes

A process can run in the foreground or in the background of a shell.

### 4.1 Foreground Process

A foreground process runs attached to the terminal and normally receives keyboard input from it.

```bash
sleep 100
```

- The command runs for 100 seconds.
- The shell waits for it to finish.
- We cannot enter another command in that same shell prompt until it finishes or is stopped.

To interrupt it, press `Ctrl + C`.

### 4.2 Background Process

To run a command in the background, add `&` at the end.

```bash
sleep 100 &
```

- The command runs in the background.
- The shell prompt becomes available again.
- The shell usually displays the job number and process ID (PID).

Example output:

```text
[1] 2450
```

Here:
- `[1]` = Job number.
- `2450` = Process ID (PID).

### 4.3 `jobs` – List Shell Jobs

```bash
jobs
```

Displays background and stopped jobs managed by the current shell.

### 4.4 `fg` – Bring a Job to Foreground

The `fg` command brings a background or stopped job to the foreground.

```bash
fg %1
```

- `fg` = Bring a job to the foreground.
- `%1` = Job number 1.

If the shell shows `[2]` for a job, use:

```bash
fg %2
```

This brings job number 2 to the foreground. `%2` is a **job number**, not a process ID.

### 4.5 `bg` – Continue a Job in Background

A job can be stopped by pressing `Ctrl + Z` while it is in the foreground.

To continue that stopped job in the background:

```bash
bg %1
```

This resumes job number 1 in the background.

**Remember:**
- `command &` = Start a command in the background.
- `jobs` = Show jobs of the current shell.
- `fg %1` = Bring job 1 to the foreground.
- `bg %1` = Continue job 1 in the background.
- `Ctrl + C` = Interrupt the foreground process.
- `Ctrl + Z` = Stop (suspend) the foreground process.

---

## 5. Process Priority – PR and NI

Linux uses process scheduling to decide which process gets CPU time.

Process priority helps the scheduler decide how to schedule processes.

### Why is Process Priority Needed?

Many processes may need CPU time at the same time. Priority and scheduling help the operating system manage CPU access among them.

### What is Niceness (NI)?

**Niceness (NI)** is a value that influences the scheduling priority of a process.

The normal nice value range is:

```text
-20 to +19
```

- `-20` = Highest priority (least nice to other processes).
- `0` = Default nice value.
- `+19` = Lowest priority (most nice to other processes).

A lower NI value generally means a higher scheduling priority.

### What is PR?

**PR (Priority)** is the priority value displayed by tools such as `ps` and `top`.

For normal scheduling, the displayed priority is related to the nice value. The exact PR display depends on the tool and scheduling policy. In common `top` output, a lower numeric PR generally represents higher priority.

**Important:** Do not assume that PR is always exactly `NI + a fixed number`. The displayed value can depend on the scheduler and tool.

### `nice` Command

The `nice` command starts a command with a chosen nice value.

```bash
nice -n 10 sleep 100
```

This starts `sleep 100` with a nice value of `10`, giving it a lower scheduling priority than the default nice value.

### `renice` Command

The `renice` command changes the nice value of an existing process.

```bash
renice 10 -p 2450
```

This sets the nice value of process `2450` to `10`.

Changing a process to a more favorable priority (a lower nice value) generally requires elevated privileges.

### Check PR and NI

```bash
ps -l
```

Or:

```bash
ps -o pid,ni,pri,comm
```

This displays the process ID, nice value, priority and command name.

---

## 6. systemd and systemctl

### What is systemd?

`systemd` is a system and service manager used by many Linux distributions.

It is commonly started as the first user-space process during boot and usually has PID 1.

It is responsible for tasks such as:
- Starting and managing system services.
- Managing system startup.
- Managing different system units.
- Helping services start in the required order.

### What is a Unit?

A **unit** is a resource or task managed by `systemd`.

Common unit types include:

| Unit Type | Meaning |
|---|---|
| `.service` | A system service or background service. |
| `.target` | A group of units used to represent a system state. |
| `.socket` | A socket used for communication or service activation. |
| `.mount` | A mount point. |
| `.timer` | A scheduled task. |

### What is systemctl?

`systemctl` is the command-line tool used to communicate with `systemd` and manage units, especially services.

### Common systemctl Commands

**Check the status of a service:**

```bash
systemctl status nginx
```

Shows whether the Nginx service is active, inactive or failed, along with status information.

**Start a service:**

```bash
sudo systemctl start nginx
```

Starts the Nginx service now.

**Stop a service:**

```bash
sudo systemctl stop nginx
```

Stops the Nginx service now.

**Restart a service:**

```bash
sudo systemctl restart nginx
```

Stops and starts the service again.

**Reload a service:**

```bash
sudo systemctl reload nginx
```

Requests the service to reload its configuration without a full restart, if the service supports reloading.

**Enable a service at boot:**

```bash
sudo systemctl enable nginx
```

Configures the service to start automatically during system boot.

**Disable a service at boot:**

```bash
sudo systemctl disable nginx
```

Prevents the service from being automatically started at boot. It does not necessarily stop a service that is already running.

**Check whether a service is enabled:**

```bash
systemctl is-enabled nginx
```

### Example: Nginx

Nginx is a web server and reverse proxy. It can receive HTTP requests and serve web pages or forward requests to an application running in the backend.

We can manage its service using `systemctl`:

```bash
sudo systemctl start nginx
systemctl status nginx
```

These commands start Nginx and then show its service status.

**Note:** Nginx may not be installed on every Linux system. These commands work when the service is installed and has that service name.

---

**END OF DAY 06 – DISK USAGE, SIGNALS, PROCESS PRIORITY AND SYSTEMCTL**
