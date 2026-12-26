DAY 04 – LINUX PERMISSIONS, SUID AND ACL
Today's Topics
- Changing file owner and group
- SUID (Set User ID)
- ACL (Access Control List)
1. Changing Owner and Group
Linux files have an owner (user) and an associated group.
chown – Change Owner
chown changes the owner of a file. It can also change the group.
sudo chown alice secret.txt
Changes the owner of secret.txt to alice.

To change both owner and group:
sudo chown alice:developers secret.txt
Owner becomes alice; group becomes developers.

To change only the group using chown:
sudo chown :developers secret.txt
chgrp – Change Group
chgrp changes only the group associated with a file.
sudo chgrp developers secret.txt
To check the owner and group:
ls -l secret.txt
Example:
-rw-r----- 1 alice developers 120 Dec 26 secret.txt
Here, alice is the owner and developers is the group.

Remember:
- chown = change owner (and optionally group)
- chgrp = change group only
- chmod = change permissions
2. SUID – Set User ID
SUID is a special permission used mainly with executable files.

When an executable has SUID enabled, it runs with the effective user ID of the file's owner, instead of the ID of the user who started it.

For example, if a program is owned by root and has SUID enabled, it can run with root's effective privileges. The program must still check what the user is allowed to do.
Why is SUID needed? Example: passwd
Suppose Alice and Bob are standard users. Password information is stored in a protected system file such as /etc/shadow. Standard users should not edit this file directly, but Bob must be able to change his own password.

Giving Bob root access would be unsafe. Giving every user write permission to /etc/shadow would also be unsafe.

Solution: Linux provides the passwd program. It is owned by root and has SUID enabled.

When Bob runs:
passwd
the program runs with the file owner's effective user ID (root). However, passwd is designed to let Bob change his own password, not freely edit everyone else's password.

Important: SUID does not make Bob the owner of the program. It gives the running executable the effective user ID of its owner. The program's own security checks are still essential.
How to set SUID
SUID is normally meaningful on executable files.

Symbolic method:
chmod u+s program
Remove SUID:
chmod u-s program
Numeric method:
chmod 4755 program
Meaning:
- 4 = SUID
- 7 = Owner has rwx
- 5 = Group has r-x
- 5 = Others have r-x
The first digit represents special permissions; the remaining three digits represent normal owner, group and other permissions.
How to identify SUID
ls -l program
Example:
-rwsr-xr-x 1 root root 15000 Dec 26 program
The s appears in the owner's execute position.
- s = SUID is set and owner's execute permission is also set.
- S = SUID is set but owner's execute permission is not set.
- x = Execute permission is set, but SUID is not set.
- - = Neither SUID nor execute permission is set in that position.
SUID should be used carefully because an unsafe SUID program can create a security risk.
3. Other Special Permissions
There are three special permission values:
Special permission	Numeric value	Symbolic command
SUID	4	chmod u+s file
SGID	2	chmod g+s file
Sticky bit	1	chmod +t directory
Examples:
chmod 2755 directory
chmod 1777 shared-directory
- SGID on a directory: New files and directories created inside it normally inherit the directory's group.
- Sticky bit on a directory: Users can generally delete or rename only their own files (or files they own), even when the directory is writable by multiple users. The /tmp directory commonly uses the sticky bit.
The special permission is written as the first digit in numeric mode. For example, 4755 means SUID plus normal permissions 755.
4. ACL – Access Control List
ACL stands for Access Control List.

Traditional Linux permissions provide access settings for the owner, group and others. ACL extends this system by allowing permissions for additional named users and groups.

Example: Alice owns project.txt. Bob needs read/write access and Charlie needs read-only access. ACL can give them separate permissions without changing the file owner.
Important ACL terms
1. Owner: The user who owns the file.
2. Owning group: The group associated with the file.
3. Named user: An additional user given an ACL entry, such as Bob.
4. Named group: An additional group given an ACL entry, such as developers.
5. Mask: The maximum effective permissions allowed for named users, named groups and the owning group.
6. Other: Everyone who does not match the owner, named-user or group entries.
ACL commands
View ACL:
getfacl project.txt
Give Bob read and write access:
setfacl -m u:bob:rw project.txt
Give the developers group read and execute access:
setfacl -m g:developers:rx project.txt
Remove Bob's named ACL entry:
setfacl -x u:bob project.txt
Remove all extended ACL entries:
setfacl -b project.txt
This removes extended ACL entries and returns the file to basic owner/group/other permissions.
5. ACL Mask
The ACL mask defines the maximum effective permissions for:
- Named users
- Named groups
- The owning group
It acts as an upper limit. The mask does not grant permissions by itself.

The mask does not limit the file owner or the other entry.
Example 1
Bob's ACL entry:
user:bob:rwx
Mask:
mask::rw-
Bob's effective permission becomes rw-, not rwx, because the mask limits the entry.
Example 2
Bob's ACL entry:
user:bob:r-x
Mask:
mask::r--
Bob's effective permission becomes r--.

The effective permission is the intersection of the ACL entry and the mask.

Set the mask:
setfacl -m m:rw project.txt
When you use getfacl, you may see an effective: comment if the mask reduces an ACL entry's permissions.
6. How Linux Checks ACL Permissions
Linux checks permissions in this order:
1. Owner check: If the user is the file owner, the owner's permissions are used.
2. Named user check: If the user has a matching named-user ACL entry, that entry (limited by the mask) is used. Linux does not continue to group or other permissions if this entry matches.
3. Group check: If the user belongs to the owning group and/or matching named groups, Linux combines the matching group permissions and applies the mask.
4. Other check: If none of the earlier entries match, the other permissions are used.
Important: A matching named-user entry takes priority over group entries. Group permissions are combined when the group-check stage applies.
7. Quick ACL Example
Give Bob read/write access:
setfacl -m u:bob:rw project.txt
Give the developers group read access:
setfacl -m g:developers:r project.txt
Check the result:
getfacl project.txt
Example output:
# file: project.txt
# owner: alice
# group: students
user::rw-
user:bob:rw-
group::r--
group:developers:r--
mask::rw-
other::---
Meaning:
- user::rw- = Owner's permissions
- user:bob:rw- = Bob's named-user permissions
- group::r-- = Owning group's permissions
- group:developers:r-- = Named group's permissions
- mask::rw- = Maximum effective permissions for the ACL group class
- other::--- = Permissions for others
8. Difference Between SUID and ACL
SUID	ACL
Special permission, mainly for executable files	Extended permission system for files and directories
Runs a program with the effective user ID of its owner	Gives detailed access permissions to named users and groups
Example: passwd	Example: Give Bob read/write access to one file
Set using chmod u+s	Set using setfacl

END OF DAY 04 – LINUX PERMISSIONS, SUID AND ACL