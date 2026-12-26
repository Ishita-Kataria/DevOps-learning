# DAY 04 – LINUX PERMISSIONS, SUID AND ACL

## Today's Topics

- Changing file owner and group
- SUID (Set User ID)
- Other special permissions: SGID and Sticky Bit
- ACL (Access Control List)

---

## 1. Changing File Owner and Group

In Linux, every file has an owner (user) and an associated group.

### `chown` – Change Owner

The `chown` command changes the owner of a file. It can also change the group.

**Change the owner:**

```bash
sudo chown alice secret.txt
```

The owner of `secret.txt` becomes `alice`.

**Change both owner and group:**

```bash
sudo chown alice:developers secret.txt
```

- Owner becomes `alice`.
- Group becomes `developers`.

**Change only the group using `chown`:**

```bash
sudo chown :developers secret.txt
```

### `chgrp` – Change Group

The `chgrp` command changes only the group associated with a file.

```bash
sudo chgrp developers secret.txt
```

### Check Owner and Group

```bash
ls -l secret.txt
```

Example output:

```text
-rw-r----- 1 alice developers 120 Dec 26 secret.txt
```

Here:
- `alice` is the owner.
- `developers` is the group.

**Remember:**

- `chown` = Change owner (and optionally group).
- `chgrp` = Change group only.
- `chmod` = Change permissions.

---

## 2. SUID – Set User ID

SUID is a special permission used mainly with executable files.

When an executable has SUID enabled, it runs with the **effective user ID of the file's owner**, instead of the ID of the user who started it.

### Why is SUID Needed? – The `passwd` Example

Suppose Alice and Bob are standard users. Password information is stored in a protected system file such as `/etc/shadow`.

- Standard users should not directly edit `/etc/shadow`.
- Bob still needs to be able to change his own password.
- Giving Bob full root access would be unsafe.

**Solution:** Linux provides the `passwd` program. It is owned by root and traditionally has SUID enabled.

When Bob runs:

```bash
passwd
```

The program runs with the file owner's effective user ID (root). However, `passwd` is designed to let Bob change his own password, not freely edit everyone else's password.

**Important:** SUID does not make Bob the owner of the program. It gives the running executable the effective user ID of its owner. The program's own security checks are still essential.

### How to Set SUID

SUID is normally meaningful on executable files.

**Symbolic method – Add SUID:**

```bash
chmod u+s program
```

**Remove SUID:**

```bash
chmod u-s program
```

**Numeric method:**

```bash
chmod 4755 program
```

Meaning of `4755`:

- `4` = SUID
- `7` = Owner has read, write and execute (`rwx`)
- `5` = Group has read and execute (`r-x`)
- `5` = Others have read and execute (`r-x`)

The first digit represents special permissions. The remaining three digits represent normal owner, group and other permissions.

### How to Identify SUID

```bash
ls -l program
```

Example output:

```text
-rwsr-xr-x 1 root root 15000 Dec 26 program
```

The `s` appears in the owner's execute position.

- `s` = SUID is set and owner's execute permission is also set.
- `S` = SUID is set, but owner's execute permission is not set.
- `x` = Execute permission is set, but SUID is not set.
- `-` = Neither SUID nor execute permission is set in that position.

**Note:** SUID should be used carefully because an unsafe SUID program can create a security risk.

---

## 3. Other Special Permissions

Linux has three special permission types:

| Special Permission | Numeric Value | Symbolic Command |
|---|---:|---|
| SUID | 4 | `chmod u+s file` |
| SGID | 2 | `chmod g+s file` |
| Sticky Bit | 1 | `chmod +t directory` |

### SGID – Set Group ID

When SGID is set on a directory, new files and directories created inside it normally inherit the directory's group.

Example:

```bash
chmod 2755 directory
```

Here, `2` represents SGID.

### Sticky Bit

The sticky bit is generally used on shared directories.

It means users can generally delete or rename only their own files (or files they own), even when the directory is writable by multiple users.

The `/tmp` directory commonly uses the sticky bit.

Example:

```bash
chmod 1777 shared-directory
```

Here, `1` represents the sticky bit.

**Remember:**

- `4` = SUID
- `2` = SGID
- `1` = Sticky Bit

The special permission is written as the first digit in numeric mode. For example, `4755` means SUID plus normal permissions `755`.

---

## 4. ACL – Access Control List

ACL stands for **Access Control List**.

Traditional Linux permissions provide access settings for:
- Owner
- Group
- Others

ACL extends this system by allowing permissions for additional named users and groups.

### Example

Suppose Alice owns `project.txt`.

- Bob needs read and write access.
- Charlie needs read-only access.

ACL can give them separate permissions without changing the file owner.

### Important ACL Terms

1. **Owner:** The user who owns the file.
2. **Owning group:** The group associated with the file.
3. **Named user:** An additional user given an ACL entry, such as Bob.
4. **Named group:** An additional group given an ACL entry, such as `developers`.
5. **Mask:** The maximum effective permissions allowed for named users, named groups and the owning group.
6. **Other:** Everyone who does not match the owner, named-user or group entries.

---

## 5. ACL Commands

### View ACL Permissions

```bash
getfacl project.txt
```

### Give Bob Read and Write Access

```bash
setfacl -m u:bob:rw project.txt
```

### Give the Developers Group Read and Execute Access

```bash
setfacl -m g:developers:rx project.txt
```

### Remove Bob's Named ACL Entry

```bash
setfacl -x u:bob project.txt
```

### Remove All Extended ACL Entries

```bash
setfacl -b project.txt
```

This removes extended ACL entries and returns the file to basic owner/group/other permissions.

---

## 6. ACL Mask

The ACL mask defines the maximum effective permissions for:

- Named users
- Named groups
- The owning group

It acts as an upper limit. **The mask does not grant permissions by itself.**

The mask does not limit the file owner or the `other` entry.

### Example 1

Bob's ACL entry:

```text
user:bob:rwx
```

Mask:

```text
mask::rw-
```

Bob's effective permission becomes `rw-`, not `rwx`, because the mask limits the entry.

### Example 2

Bob's ACL entry:

```text
user:bob:r-x
```

Mask:

```text
mask::r--
```

Bob's effective permission becomes `r--`.

The effective permission is the **intersection of the ACL entry and the mask**. In simple words, only permissions allowed by both are effective.

### Set the ACL Mask

```bash
setfacl -m m:rw project.txt
```

When you use `getfacl`, you may see an `effective:` comment if the mask reduces an ACL entry's permissions.

---

## 7. How Linux Checks ACL Permissions

Linux checks ACL permissions in this order:

1. **Owner check:** If the user is the file owner, the owner's permissions are used.
2. **Named user check:** If the user has a matching named-user ACL entry, that entry (limited by the mask) is used. Linux does not continue to group or other permissions if this entry matches.
3. **Group check:** If the user belongs to the owning group and/or matching named groups, Linux combines the matching group permissions and applies the mask.
4. **Other check:** If none of the earlier entries match, the `other` permissions are used.

**Important points:**

- A matching named-user entry takes priority over group entries.
- Matching group permissions are combined during the group-check stage.
- The ACL mask limits the effective permissions of the group class.

---

## 8. Quick ACL Example

Give Bob read and write access:

```bash
setfacl -m u:bob:rw project.txt
```

Give the developers group read access:

```bash
setfacl -m g:developers:r project.txt
```

Check the result:

```bash
getfacl project.txt
```

Example output:

```text
# file: project.txt
# owner: alice
# group: students
user::rw-
user:bob:rw-
group::r--
group:developers:r--
mask::rw-
other::---
```

### Meaning of the Output

- `user::rw-` = Owner's permissions.
- `user:bob:rw-` = Bob's named-user permissions.
- `group::r--` = Owning group's permissions.
- `group:developers:r--` = Named group's permissions.
- `mask::rw-` = Maximum effective permissions for the ACL group class.
- `other::---` = Permissions for others.

---

## 9. Difference Between SUID and ACL

| SUID | ACL |
|---|---|
| A special permission, mainly used with executable files. | An extended permission system for files and directories. |
| Runs a program with the effective user ID of its owner. | Gives detailed access permissions to named users and groups. |
| Example: `passwd` program. | Example: Give Bob read/write access to one file. |
| Set using `chmod u+s`. | Set using `setfacl`. |

---

## 10. SUID – Questions and Answers

**Q1. What is SUID?**  
SUID (Set User ID) is a special permission that makes an executable run with the effective user ID of its file owner.

**Q2. Why is SUID used?**  
It allows a program to perform specific tasks with the file owner's effective privileges while still applying the program's own security checks.

**Q3. Give one real-life example of SUID.**  
The `passwd` program is a common example. It allows a standard user to change their own password even though password information is stored in a protected file.

**Q4. How can we set SUID?**  
Using the symbolic command:

```bash
chmod u+s program
```

Or using the numeric command:

```bash
chmod 4755 program
```

**Q5. How can we remove SUID?**

```bash
chmod u-s program
```

**Q6. What is the difference between `s` and `S` in `ls -l` output?**  
- `s` means SUID and owner's execute permission are both set.
- `S` means SUID is set, but owner's execute permission is not set.

**Q7. What is the numeric value of SUID?**  
The numeric value of SUID is `4`.

**Q8. Does SUID make the user the owner of the file?**  
No. It only makes the running executable use the file owner's effective user ID.

---

**END OF DAY 04 – LINUX PERMISSIONS, SUID AND ACL**
