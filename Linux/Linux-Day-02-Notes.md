# DAY 02 – LINUX FILE AND DIRECTORY OPERATIONS

## Today's Topics

- Copying files and directories
- Moving and renaming files/directories
- Removing files and directories
- Viewing file contents
- Finding files and directories
- Hard links and symbolic (soft) links

## 1. Copying Files and Directories – `cp`

The `cp` command is used to copy files and directories from one location to another.

### Copy a file

**Syntax:**
```bash
cp source_file destination
```

**Example:**
```bash
cp file1.txt backup.txt
```
Creates a copy of `file1.txt` named `backup.txt`.

### Copy a file into another directory

```bash
cp file1.txt Documents/
```
Copies `file1.txt` into the `Documents` directory.

### Copy a complete directory

Use `-r` (recursive) to copy a directory and everything inside it.

```bash
cp -r source_dir destination_dir
```

**Example:**
```bash
cp -r project backup/
```
Copies the `project` directory and its contents into `backup/`.

### Copy only the contents of a directory

```bash
cp -r source_dir/* destination_dir/
```

This copies the non-hidden contents of `source_dir` into `destination_dir`, without creating another enclosing directory.

**Important:** `*` does not normally match hidden files (names beginning with `.`). To copy hidden and non-hidden contents too, use:

```bash
cp -a source_dir/. destination_dir/
```

The destination directory should already exist.

### What is `*`?

`*` is a shell glob pattern (wildcard) that matches zero or more characters in filenames. Before the command runs, the shell expands the pattern into matching names.

**Example:**
```bash
ls *.java
```
Lists files in the current directory whose names end in `.java`.

Other useful glob patterns:

| Pattern | Meaning |
|---|---|
| `*.txt` | All names ending in `.txt` |
| `file?.txt` | `?` matches exactly one character |
| `file[123].txt` | Matches `file1.txt`, `file2.txt` or `file3.txt` |

## 2. Moving and Renaming – `mv`

The `mv` command is used to move files/directories or rename them.

### Move a file to another directory

```bash
mv file1.txt Documents/
```
Moves `file1.txt` into `Documents/`. It is no longer in its original location.

### Rename a file

```bash
mv oldname.txt newname.txt
```
Renames `oldname.txt` to `newname.txt` in the same directory.

### Move and rename at the same time

```bash
mv file1.txt Documents/file2.txt
```
Moves the file into `Documents/` and gives it the new name `file2.txt`.

### Move a directory

```bash
mv project backup/
```
Moves the `project` directory into `backup/`.

### Difference between `cp` and `mv`

| `cp` | `mv` |
|---|---|
| Creates a copy at the destination | Moves the original item to the destination |
| Original remains in its location | Original is no longer at its old location |
| Use `cp -r` for directories | Can move directories without `-r` |

## 3. Removing Files and Directories – `rm`

The `rm` command removes files and directories.

### Remove a file

```bash
rm file.txt
```

### Remove multiple files

```bash
rm file1.txt file2.txt
```

### Remove a directory and everything inside it

```bash
rm -r folder/
```

`-r` means recursive: it removes the directory and its contents, including subdirectories.

### Remove an empty directory

```bash
rmdir folder/
```

### Question: How can we delete the contents of a directory but keep the directory itself?

For non-hidden files and directories:

```bash
rm -r folder/*
```

This keeps `folder/` itself but removes its non-hidden contents.

**Important:** `*` does not normally match hidden files. To remove hidden and non-hidden contents while keeping the directory itself, use:

```bash
find folder/ -mindepth 1 -maxdepth 1 -exec rm -r -- {} +
```

This removes each item directly inside `folder/`, including hidden items, without removing `folder/` itself.

**Important points:**
- Linux `rm` normally does not use a Recycle Bin. Deleted files may be difficult or impossible to recover.
- Check the path with `pwd` and `ls` before deleting.
- Be careful while using `rm -r`.
- `sudo` gives extra privileges; it does not make a command safer.

## 4. Viewing File Contents

### `cat` – Display the complete file

```bash
cat file.txt
```
Displays the entire file content in the terminal.

### `head` – Display the first 10 lines

```bash
head file.txt
```

Display a specific number of lines:

```bash
head -n 5 file.txt
```
Displays the first 5 lines.

### `tail` – Display the last 10 lines

```bash
tail file.txt
```

Display a specific number of lines:

```bash
tail -n 2 file.txt
```
Displays the last 2 lines.

**Note:** `tail -n 2` means the last 2 lines, not line number 2.

### Follow a file as it grows

```bash
tail -f app.log
```
Continuously displays new lines added to the file. This is useful for monitoring application logs. Press `Ctrl + C` to stop.

### `less` – Read a large file page by page

```bash
less file.txt
```

Useful keys inside `less`:
- `Space` – Next page
- `b` – Previous page
- `/word` – Search for a word
- `q` – Quit

## 5. Finding Files and Directories – `find`

The `find` command searches for files and directories in real time within a specified path.

**Syntax:**
```bash
find <path> <condition>
```

### Find by name

```bash
find . -name "file.txt"
```
Searches for `file.txt` from the current directory (`.`), including its subdirectories.

### Find only files

```bash
find . -type f -name "file.txt"
```
`-type f` searches only regular files.

### Find only directories

```bash
find . -type d -name "folder"
```
`-type d` searches only directories.

### Find files modified within the last 1 day

```bash
find . -type f -mtime -1
```

### Find files modified more than 1 day ago

```bash
find . -type f -mtime +1
```

### Find files modified between 1 and 2 days ago

```bash
find . -type f -mtime 1
```

**Understanding `-mtime`:**
- `-mtime -1` – Modified less than 1 day ago.
- `-mtime +1` – Modified more than 1 day ago, based on complete 24-hour periods.
- `-mtime 1` – Between 1 and 2 days ago, based on 24-hour periods.

For more precise time ranges, `-mmin` can be used. It measures minutes instead of days.

### Search from the entire filesystem

```bash
sudo find / -name "file.txt"
```
Searches from `/` (the root of the filesystem). It may take time and can show permission warnings.

**Note:** Use `sudo` only when you genuinely need permission to inspect protected locations. It is not required for every `Permission denied` message.

## 6. `find` vs `locate`

Both commands help search for files, but they work differently.

### `find`
- Searches the filesystem when the command is run.
- Can search by name, type, modification time, size and more.
- May be slower when searching a large filesystem.

**Example:**
```bash
find /home -name "notes.txt"
```

### `locate`
- Searches a pre-built database of file paths.
- Usually much faster than `find`.
- The database may be outdated, so newly created or moved files might not appear until the database is updated.

On Ubuntu, the package is commonly `plocate` (older systems may use `mlocate`).

Install and update the database:

```bash
sudo apt update
sudo apt install plocate
sudo updatedb
```

Search:

```bash
locate notes.txt
```

**Remember:**
- `apt` is Ubuntu/Debian's package manager.
- `apt update` refreshes package lists; it does not install or upgrade all packages.
- `apt install` installs a package.
- `updatedb` updates the file-location database used by `locate`.

## 7. Hard Links and Inodes

### What is an inode?

An inode (index node) is a data structure used by Linux filesystems to store information about a file, such as:
- File type and permissions
- Owner and group
- File size
- Timestamps
- Pointers to the file's data blocks

The filename is stored in a directory entry, which refers to the file's inode.

**Important:** A file can have more than one filename. Multiple directory entries can refer to the same inode.

### What is a Hard Link?

A hard link is another directory entry (another name) that points to the same inode as the original file.

- It is not a separate copy of the file.
- Both names refer to the same underlying file data.
- Changes made through one name are visible through the other name.
- Removing one name does not remove the data while another hard link still exists.

**Syntax:**
```bash
ln original_file hardlink_name
```

**Example:**
```bash
echo "Hello Linux" > file1.txt
ln file1.txt file2.txt
```

Check inode numbers:

```bash
ls -li file1.txt file2.txt
```

Both files should show the same inode number.

### What happens if the original file is deleted?

If `file1.txt` is removed:

```bash
rm file1.txt
```

`file2.txt` still works because it is another name for the same inode. The file data is removed only when its link count reaches zero and no process is still using it.

### Advantages of Hard Links

1. No extra copy of file data is created.
2. The data remains accessible if one of the names is deleted.
3. Useful when the same file needs to be available through multiple names.

### Limitations of Hard Links

1. Normally, hard links cannot be created for directories.
2. Hard links cannot cross filesystem boundaries.
3. They refer to the same file data, not an independent copy.

## 8. Soft Link / Symbolic Link

A symbolic link (soft link) is a special file that stores the path to another file or directory.

It is similar to a shortcut.

**Syntax:**
```bash
ln -s target_path symlink_name
```

**Example – Create a symbolic link to a file:**
```bash
ln -s file1.txt softlink.txt
```

**Example – Create a symbolic link to a directory:**
```bash
ln -s /home/ubuntu/Documents Documents_link
```

Check links:

```bash
ls -l
```

A symbolic link is displayed with `->` pointing to its target path.

### What happens if the original file is deleted?

If the target file is deleted or moved, the symbolic link may become a broken (dangling) link because its stored path no longer resolves.

Deleting the symbolic link:

```bash
rm softlink.txt
```

removes only the link, not the original target file.

### Advantages of Symbolic Links

1. Can point to files as well as directories.
2. Can point across different filesystems.
3. Can point to a path that does not currently exist.
4. Useful for shortcuts and flexible directory references.

### Hard Link vs Soft Link

| Hard Link | Soft Link (Symbolic Link) |
|---|---|
| Points to the same inode as the original | Stores the target path |
| Shares the original inode number | Has its own inode number |
| Normally cannot link directories | Can link files and directories |
| Cannot cross filesystem boundaries | Can cross filesystem boundaries |
| Still works if another filename is deleted | May break if the target is deleted or moved |
| Created using `ln` | Created using `ln -s` |

**Important:** A hard link is not a shortcut. It is another name for the same underlying file. A symbolic link is closer to a shortcut.

---

**END OF DAY 02 – LINUX FILE AND DIRECTORY OPERATIONS**
