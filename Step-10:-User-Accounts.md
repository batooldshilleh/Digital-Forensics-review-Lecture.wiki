## Step 10: User Accounts

This step covers how to view and analyze user account information on a Linux system. You'll use commands to inspect user and group details, check password hashes, and compare password files.

### 1. View User Information

1. **Display User Accounts with `cat /etc/passwd`:**

   The `/etc/passwd` file contains essential information about user accounts. Run the following command to view its contents:

   ```bash
   cat /etc/passwd
   ```

   - This file includes details such as username, hashed password placeholder, user ID (UID), primary group ID (GID), and more.

### 2. View Group Information

1. **Display Group Information with `cat /etc/group`:**

   The `/etc/group` file contains information about groups. Use this command to view its contents:

   ```bash
   cat /etc/group
   ```

   - It shows group names, hashed password placeholders for groups, group IDs (GIDs), and group members.

### 3. View Shadow File for Password Information

1. **Display Password Information with `sudo cat /etc/shadow`:**

   The `/etc/shadow` file holds encrypted passwords and password expiration details. Run:

   ```bash
   sudo cat /etc/shadow
   ```

   - This file includes fields like username, encrypted password, last password change date, minimum days between password changes, maximum days before a password must be changed, and expiration days.

### 4. List Backup and Current Password Files

1. **List Password Files with `ls /etc/passwd*`:**

   To list all versions of the password file, including backups:

   ```bash
   ls /etc/passwd*
   ```

   - This will show both the current and backup files.

### 5. Compare Password Files

1. **Compare Password Files with `sudo diff /etc/passwd /etc/passwd-`:**

   To compare the current password file with its backup:

   ```bash
   sudo diff /etc/passwd /etc/passwd-
   ```

   - This command will display differences between the current and the backup password files, if any.

### References

- [Linux `cat` Command](https://man7.org/linux/man-pages/man1/cat.1.html)
- [Linux `ls` Command](https://man7.org/linux/man-pages/man1/ls.1.html)
- [Linux `diff` Command](https://man7.org/linux/man-pages/man1/diff.1.html)
- [Linux `shadow` File](https://man7.org/linux/man-pages/man5/shadow.5.html)
