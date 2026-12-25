DAY 03 – LINUX ARCHIVING, COMPRESSION, USERS AND PERMISSIONS
Today's Topics
- Archiving and compression
- Basic use of vi / vim
- User management
- sudo and su
- Linux file and directory permissions
1. Archiving and Compression
Compression
Compression means reducing the size of a file so that it takes less storage space.
- gzip is a common Linux compression tool.
- It usually creates a compressed file with the .gz extension.
- Example: notes.txt becomes notes.txt.gz.
gzip notes.txt
To decompress it:
gunzip notes.txt.gz
Archiving
Archiving means collecting multiple files and/or directories into one archive file.
- tar stands for Tape Archive. The name comes from its original use for storing backups on magnetic tapes.
- tar combines files into one archive. By itself, it does not compress the archive.
- Compression can be added using a compression option such as -z.
Important tar options
Option	Meaning
-c	Create an archive
-x	Extract an archive
-v	Verbose: show files being processed
-f	Specify the archive filename
-z	Use gzip compression
Creating an archive
Syntax:
tar -cvf archive.tar file1.txt file2.txt
Example:
tar -cvf documents.tar notes.txt assignment.txt
This creates documents.tar containing both files. The original files remain unchanged.

To archive a directory:
tar -cvf backup.tar Documents/
Creating a compressed archive
Use -z with tar to compress the archive using gzip.
tar -czvf backup.tar.gz Documents/
This creates a compressed archive named backup.tar.gz.

Remember:
- .tar = archive only
- .tar.gz or .tgz = archive + gzip compression
Listing archive contents
To see the files inside an archive without extracting them:
tar -tvf backup.tar
For a gzip-compressed archive:
tar -tzvf backup.tar.gz
Extracting an archive
Extract a normal .tar archive:
tar -xvf backup.tar
Extract a gzip-compressed .tar.gz archive:
tar -xzvf backup.tar.gz
Meaning of -xzvf:
- -x = extract
- -z = handle gzip compression
- -v = show the files being extracted
- -f = use the archive filename that follows
Extracting a particular file
To extract only notes.txt from a .tar archive:
tar -xvf backup.tar notes.txt
For a .tar.gz archive:
tar -xzvf backup.tar.gz notes.txt
The file path must match the path stored inside the archive. Use tar -tf backup.tar to check the stored names.
2. Basic vi / vim Editor
A text editor is used to create and edit text files.
- vi is a traditional Linux text editor.
- vim means Vi Improved. It is an improved version of vi.
- nano is another text editor and is generally simpler for beginners.
Open or create a file using:
vim notes.txt
Two basic modes in Vim
1. Normal mode (command mode): The default mode. Used for navigation and commands.
2. Insert mode: Used to type or edit text.
Basic steps:
1. Open a file: vim notes.txt
2. Press i to enter Insert mode.
3. Type or edit your text.
4. Press Esc to return to Normal mode.
5. Type :wq and press Enter to save and quit.
Useful Vim commands
Command	Meaning
i	Enter Insert mode
Esc	Return to Normal mode
:w	Save the file
:q	Quit
:wq	Save and quit
:q!	Quit without saving changes
For now, knowing how to open a file, enter Insert mode, return with Esc, and save with :wq is enough.
3. User Management
Linux is a multi-user operating system. Multiple users can have separate accounts and permissions.
Types of users
1. Standard user: Has limited permissions. They generally need permission or sudo for administrative tasks.
2. Root user: The superuser with administrative privileges across the system. Use root privileges carefully.
Important user commands
whoami
Displays the username of the currently logged-in user.
whoami
id
Displays the user's UID, primary GID, and group memberships.
id
- UID = User ID
- GID = Group ID
su
su means Switch User. It is used to switch to another user account.
su username
Switches to the specified user. It generally keeps more of the current environment.
su - username
Switches to the specified user with a login environment, loading that user's login settings and normally changing to their home directory.

To switch to the root account:
su -
The command may ask for the target account's password.
4. sudo – Superuser Do
sudo allows an authorized user to run a command with the privileges of another user, usually root.

Syntax:
sudo command
Example:
sudo apt update
This runs apt update with administrative privileges.

To run a command as a particular user:
sudo -u username command
How does sudo work?
- Linux checks the sudoers configuration to see whether the user is allowed to run the requested command.
- If allowed, sudo runs the command with the permitted user's privileges.
- It may ask for the current user's password.
- sudo access is controlled by the system administrator.
/etc/sudoers
/etc/sudoers is the main configuration file that defines who can use sudo and which commands they can run.

Use visudo to edit this file safely because it checks the configuration for syntax errors.
sudo visudo
A simplified rule format is:
who  where=(run-as-user)  commands
Meaning:
- who = Which user or group gets permission
- where = On which host the rule applies
- run-as-user = Which user they are allowed to become
- commands = Which commands they are allowed to run
Do not edit the sudoers file casually. A wrong configuration can prevent users from using sudo.
5. Linux Permission System
Linux controls access to files and directories using ownership and permissions.
Three types of ownership
1. User (u): The owner of the file.
2. Group (g): The group associated with the file.
3. Other (o): Everyone else on the system.
Three types of permissions
Permission	Symbol	Numeric value	Meaning for a file
Read	r	4	View file contents
Write	w	2	Modify file contents
Execute	x	1	Run the file as a program or script
Understanding ls -l
Command:
ls -l
Example output:
-rwxr-xr-- 1 user students 1200 Dec 25 notes.txt
The first character shows the file type:
- - = Regular file
- d = Directory
- l = Symbolic link
The next nine characters are permissions, divided into three groups:
-rwxr-xr--
  |   |  |
  u   g  o
- rwx = Owner permissions
- r-x = Group permissions
- r-- = Other permissions
In the example, the owner has read, write and execute permissions; the group has read and execute permissions; others have read permission only.
Changing permissions with chmod
chmod means change mode. It changes file or directory permissions; it does not change the owner or group.

There are two common ways to use it.
A. Symbolic method
Syntax:
chmod who+permission filename
Examples:
chmod u+r notes.txt
Adds read permission for the owner.
chmod u-x script.sh
Removes execute permission from the owner.
chmod g+w notes.txt
Adds write permission for the group.
chmod o-r notes.txt
Removes read permission from others.

Symbols:
- u = User/owner
- g = Group
- o = Others
- a = All (user, group and others)
- + = Add permission
- - = Remove permission
- = = Set permissions exactly
B. Numeric method
Permission values:
- Read (r) = 4
- Write (w) = 2
- Execute (x) = 1
Add the values to get each owner's permission number.
Permission	Calculation	Number
---	0	0
--x	1	1
-w-	2	2
-wx	2 + 1	3
r--	4	4
r-x	4 + 1	5
rw-	4 + 2	6
rwx	4 + 2 + 1	7
There are three digits in a numeric permission:
1. First digit = Owner
2. Second digit = Group
3. Third digit = Others
Example:
chmod 644 notes.txt
644 means:
- Owner = 6 = rw-
- Group = 4 = r--
- Others = 4 = r--
So the permission becomes:
-rw-r--r--
Another example:
chmod 755 script.sh
This gives the owner rwx, and gives the group and others r-x.

Why are the values 4, 2 and 1?

They represent binary place values: 100, 010 and 001. Adding them gives a unique number for each combination of read, write and execute permissions.
Permissions on directories
For a directory, permissions have slightly different meanings:
Permission	Meaning for a directory
Read (r)	List the names of items inside the directory
Write (w)	Create, delete or rename entries inside the directory (usually requires execute permission too)
Execute (x)	Enter the directory using cd and access items when their names are known
A directory usually needs execute permission to access its contents. Read permission alone does not allow normal traversal into it.
6. Changing File Ownership
Remember: chmod changes permissions, while chown and chgrp change ownership information.
chown
Changes the owner of a file.
sudo chown username notes.txt
Changes the owner to username.

To change both owner and group:
sudo chown username:groupname notes.txt
chgrp
Changes the group associated with a file.
sudo chgrp groupname notes.txt
END OF DAY 03 – LINUX ARCHIVING, COMPRESSION, USERS AND PERMISSIONS