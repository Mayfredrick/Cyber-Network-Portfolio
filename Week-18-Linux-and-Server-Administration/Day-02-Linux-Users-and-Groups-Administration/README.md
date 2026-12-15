# Week 18 – Day 2: Linux Users and Groups Administration

## Lab Overview

**Platform:** CentOS Stream 10  
**Environment:** VMware Workstation  
**Lab User:** `dogo`  
**Practice Account:** `linuxuser1`  
**Practice Group:** `it_support_lab`

### Objective

Learn how to administer Linux user accounts, groups, passwords, account properties, and password-aging policies using command-line tools.

## 1. Inspecting User Accounts

Used:

```bash
id
cat /etc/passwd
grep '^dogo:' /etc/passwd
```

Verified the existing administrative user's identity:

- Username: `dogo`
- UID: `1000`
- Primary GID: `1000`
- Supplementary group: `wheel`
- Home directory: `/home/dogo`
- Login shell: `/bin/bash`

Reviewed the seven fields in `/etc/passwd`:

1. Username
2. Password placeholder
3. User ID (UID)
4. Primary Group ID (GID)
5. User description
6. Home directory
7. Login shell

## 2. Inspecting Linux Groups

Used:

```bash
cat /etc/group
grep '^wheel:' /etc/group
```

Verified that `dogo` belongs to the `wheel` group, which commonly provides administrative privileges through sudo configuration.

## 3. Creating a Linux User

Created the practice account:

```bash
sudo useradd linuxuser1
```

Verified:

```bash
id linuxuser1
```

Results:

- Username: `linuxuser1`
- UID: `1001`
- Primary group: `linuxuser1`
- Primary GID: `1001`

Set the account password:

```bash
sudo passwd linuxuser1
```

Verified password status:

```bash
sudo passwd -S linuxuser1
```

The `P` status indicated that a password was set.

## 4. Verifying the Home Directory

Used:

```bash
getent passwd linuxuser1
ls -ld /home/linuxuser1
```

Verified:

- Home directory: `/home/linuxuser1`
- Owner: `linuxuser1`
- Group: `linuxuser1`
- Permissions: `700`

The `700` permission setting allows the owner full access while denying group and other users access.

## 5. Creating and Managing Groups

Created a supplementary practice group:

```bash
sudo groupadd it_support_lab
```

Verified the group:

```bash
getent group it_support_lab
```

Result:

- Group name: `it_support_lab`
- GID: `1002`

Added the practice user:

```bash
sudo usermod -aG it_support_lab linuxuser1
```

Verified membership:

```bash
id linuxuser1
getent group it_support_lab
```

Final membership:

| Group | Type | GID |
|---|---|---:|
| linuxuser1 | Primary | 1001 |
| it_support_lab | Supplementary | 1002 |

**Important:** The `-a` option appends supplementary group membership without replacing existing supplementary groups.

## 6. Updating User Account Information

Updated the account description:

```bash
sudo usermod -c "Linux Support Lab Account" linuxuser1
```

Verified:

```bash
getent passwd linuxuser1
```

Confirmed the updated comment field:

`Linux Support Lab Account`

## 7. Password Aging and Account Expiration

Inspected password-aging settings:

```bash
sudo chage -l linuxuser1
```

Verified settings:

| Setting | Result |
|---|---|
| Last password change | December 15, 2026 |
| Password expiration | Never |
| Password inactive | Never |
| Account expiration | Never |
| Minimum password age | 0 days |
| Maximum password age | 99,999 days |
| Warning period | 7 days |

No password-aging settings were changed during this inspection.

## 8. Locking and Unlocking User Accounts

Practiced both password-locking methods.
Using `passwd`:

```bash
sudo passwd -l linuxuser1
sudo passwd -u linuxuser1
```
Using `usermod`:

```bash
sudo usermod -L linuxuser1
sudo usermod -U linuxuser1
```
Verified the final password status:

```bash
sudo passwd -S linuxuser1
```
Final status: `P` (password set and unlocked).

These commands control password-based authentication. They do not necessarily disable every possible authentication method.

## 9. Checking Active Login Sessions

Used:

```bash
who
whoami
```
Verified the active local session:

- User: `dogo`
- Terminal: `tty2`
- Session type: Local

Confirmed that the current login account was `dogo`, not `linuxuser1`.

## Skills Practiced

- Linux user administration
- User and group identification
- Creating and managing local accounts
- Creating Linux groups
- Primary and supplementary group membership
- User account descriptions
- Password management
- Password-aging inspection
- Account locking and unlocking
- Home directory ownership and permissions
- Login session inspection
- Linux command-line administration

## Lab Outcome

Successfully created and configured the `linuxuser1` practice account and the `it_support_lab` group.

Verified the user's UID, primary group, supplementary group membership, home directory, account description, and password status.

The practice account was left unlocked and available for future Linux administration exercises.

