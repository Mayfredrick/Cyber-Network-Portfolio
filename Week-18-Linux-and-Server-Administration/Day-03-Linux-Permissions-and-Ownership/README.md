# Week 18 Day 3 – Linux File Permissions and Ownership

## Lab Information

- **Week:** 18
- **Day:** 3
- **Lab ID:** IN-1803
- **Operating System:** CentOS Stream 10
- **Primary User:** `dogo`
- **Additional User:** `linuxuser1`
- **Group:** `it_support_lab`
- **Environment:** VMware Workstation

## 1. Lab Objectives

The purpose of this lab was to develop practical Linux file permission and ownership administration skills.

Objectives included:

- Understanding Linux file and directory permissions.
- Using numeric and symbolic permission modes.
- Changing file ownership and group ownership.
- Managing shared directory permissions.
- Understanding the setgid directory bit.
- Configuring Access Control Lists (ACLs).
- Testing file access between Linux users.

## 2. Understanding Linux Permissions

Inspected file permissions using:

```bash
ls -l /etc/passwd
```

Observed:

```text
-rw-r--r--. 1 root root 2579 Dec 15 08:07 /etc/passwd
```

Permission breakdown:

- Owner: Read and write.
- Group: Read only.
- Others: Read only.

Reviewed the three permission types:

| Permission | Meaning | Numeric Value |
|---|---|---:|
| Read (r) | Read file contents | 4 |
| Write (w) | Modify file contents | 2 |
| Execute (x) | Execute or traverse | 1 |

## 3. Creating a Practice Directory

Created a dedicated directory for the lab:

```bash
mkdir -p ~/linux-day3-practice
```

Created a practice file:

```bash
touch ~/linux-day3-practice/permissions.txt
```

Inspected the file:

```bash
ls -l ~/linux-day3-practice/permissions.txt
```

## 4. Changing File Permissions

Practiced numeric permission modes.

### Permission mode 700

```bash
chmod 700 ~/linux-day3-practice/permissions.txt
```

Owner has full access; group and others have no access.

### Permission mode 755

```bash
chmod 755 ~/linux-day3-practice/permissions.txt
```

Owner has full access; group and others have read and execute access.

### Symbolic permissions

```bash
chmod o-x ~/linux-day3-practice/permissions.txt
```

Removed execute permission from others.

The resulting permissions were `754`.

## 5. Ownership and Group Administration

Changed the file's group:

```bash
sudo chgrp it_support_lab ~/linux-day3-practice/permissions.txt
```

Changed the file owner:

```bash
sudo chown linuxuser1 ~/linux-day3-practice/permissions.txt
```

Restored the original ownership:

```bash
sudo chown dogo:dogo ~/linux-day3-practice/permissions.txt
```

Verified ownership and permissions using:

```bash
ls -l ~/linux-day3-practice/permissions.txt
```

## 6. Directory Permissions

Practiced changing directory permissions.

```bash
chmod 700 ~/linux-day3-practice
```

Restored standard directory permissions:

```bash
chmod 755 ~/linux-day3-practice
```

Verified directory permissions using:

```bash
ls -ld ~/linux-day3-practice
```

## 7. Shared Directory and Group Ownership

Created a shared directory:

```bash
mkdir ~/linux-day3-practice/shared
```

Changed its group ownership:

```bash
sudo chgrp it_support_lab ~/linux-day3-practice/shared
```

Enabled the setgid bit:

```bash
sudo chmod g+s ~/linux-day3-practice/shared
```

Created a shared file:

```bash
touch ~/linux-day3-practice/shared/team-notes.txt
```

Verified that the new file inherited the `it_support_lab` group.

Added group write permission:

```bash
chmod g+w ~/linux-day3-practice/shared/team-notes.txt
```

Verified permissions:

```text
-rw-rw-r--. 1 dogo it_support_lab 0 ...
```

## 8. Troubleshooting Directory Access with ACLs

Initially, `linuxuser1` could not access the shared file.

Tested access:

```bash
sudo -u linuxuser1 cat /home/dogo/linux-day3-practice/shared/team-notes.txt
```

The command returned:

```text
Permission denied
```

Investigation revealed that `/home/dogo` had restrictive permissions:

```text
drwx------. 19 dogo dogo ...
```

The home directory did not allow `linuxuser1` to traverse it.

Instead of making the entire home directory accessible, configured a user-specific ACL:

```bash
sudo setfacl -m u:linuxuser1:--x /home/dogo
```

Verified the ACL:

```bash
getfacl /home/dogo
```

Relevant output:

```text
user::rwx
user:linuxuser1:--x
group::---
mask::--x
other::---
```

This granted `linuxuser1` execute-only (directory traversal) access without granting permission to list the home directory.

Retested access:

```bash
sudo -u linuxuser1 cat /home/dogo/linux-day3-practice/shared/team-notes.txt
```

The command completed without a permission error.

## 9. Testing Shared File Write Access

Tested writing to the shared file as `linuxuser1`:

```bash
sudo -u linuxuser1 bash -c 'echo "Shared file access tested by linuxuser1" >> /home/dogo/linux-day3-practice/shared/team-notes.txt'
```

Verified the contents:

```bash
cat ~/linux-day3-practice/shared/team-notes.txt
```

Observed:

```text
Shared file access tested by linuxuser1
```

Verified ownership and permissions:

```text
-rw-rw-r--. 1 dogo it_support_lab 40 ...
```

The original owner remained `dogo`, while the group provided shared write access.

## 10. Testing Setgid Group Inheritance

Changed the shared directory permissions to `2775`:

```bash
sudo chmod 2775 ~/linux-day3-practice/shared
```

This enabled group write access while retaining setgid.

Created a file as `linuxuser1`:

```bash
sudo -u linuxuser1 touch ~/linux-day3-practice/shared/linuxuser1-created.txt
```

Verified ownership:

```bash
ls -l ~/linux-day3-practice/shared/
```

Observed:

```text
-rw-r--r--. 1 linuxuser1 it_support_lab 0 ... linuxuser1-created.txt
-rw-rw-r--. 1 dogo       it_support_lab 40 ... team-notes.txt
```

The new file automatically inherited the `it_support_lab` group.

**Important:** Setgid controls group inheritance. It does not automatically grant group write permission on newly created files.

## 11. Testing Group Write Permissions

Changed the new file's permissions:

```bash
sudo chmod 664 ~/linux-day3-practice/shared/linuxuser1-created.txt
```

Verified:

```text
-rw-rw-r--. 1 linuxuser1 it_support_lab 0 ...
```

Tested group write access:

```bash
sudo -u linuxuser1 bash -c 'echo "Group write permission verified" >> /home/dogo/linux-day3-practice/shared/linuxuser1-created.txt'
```

Verified the contents:

```bash
cat ~/linux-day3-practice/shared/linuxuser1-created.txt
```

Observed:

```text
Group write permission verified
```

The write operation completed successfully.

## 12. Final Directory Verification

Verified the shared directory:

```bash
ls -ld ~/linux-day3-practice/shared
```

Observed:

```text
drwxrwsr-x. 2 dogo it_support_lab 58 ... /home/dogo/linux-day3-practice/shared/
```

This confirmed:

- Owner: `dogo`
- Group: `it_support_lab`
- Directory permissions: `2775`
- Setgid bit: Enabled
- Group write access: Enabled

## 13. Skills Demonstrated

- Linux permission management.
- Numeric and symbolic `chmod`.
- File and directory ownership administration.
- Group ownership management.
- Shared directory configuration.
- Setgid inheritance.
- ACL configuration and verification.
- Cross-user file access troubleshooting.
- Linux least-privilege access management.

## 14. Security Lessons

1. Apply the principle of least privilege when granting directory access.
2. Avoid making personal home directories broadly accessible just to share files.
3. Use groups to manage shared resource permissions.
4. Understand the difference between file permissions and directory permissions.
5. Use ACLs when standard owner/group/other permissions are insufficient.
6. Remember that setgid directories control group inheritance, not automatic write permissions.
7. Verify permissions after every administrative change.

## 15. Lab Conclusion

Successfully completed the Linux File Permissions and Ownership lab on CentOS Stream 10.

Configured file and directory permissions, changed ownership and group membership, created a shared directory, enabled setgid group inheritance, and configured ACL-based directory traversal.

Successfully tested file reading, writing, and creation using a second Linux user.

The lab strengthened practical Linux administration and access-control troubleshooting skills.
