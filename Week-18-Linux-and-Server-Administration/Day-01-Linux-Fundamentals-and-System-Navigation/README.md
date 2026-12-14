# Week 18 – Day 1: Linux Fundamentals and System Navigation

## Lab Overview

**Lab:** Linux Fundamentals and System Navigation  
**Operating System:** CentOS Stream 10 (Coughlan)  
**Virtualization Platform:** VMware Workstation  
**Username:** `dogo`

## Objectives

- Identify Linux distribution and kernel version.
- Understand Linux users, groups, and sudo privileges.
- Navigate the Linux filesystem.
- Work with files and directories.
- Understand absolute and relative paths.
- Inspect system resources and storage.
- Review network configuration and connectivity.
- Inspect environment variables and installed packages.

## 1. System Identification

Commands used:

```bash
cat /etc/os-release
whoami
hostname
hostnamectl
uname -r
uname -a
arch
```

Verified results:

- Distribution: CentOS Stream 10 (Coughlan)
- Architecture: x86_64
- Running kernel: `6.12.0-284.el10.x86_64`
- Username: `dogo`
- Transient hostname: `localhost`
- Static hostname: Unset
- Virtualization: VMware

## 2. Users and Privileges

Commands used:

```bash
whoami
id
groups
sudo -v
sudo whoami
```

Results:

- User: `dogo`
- Primary group: `dogo`
- Additional group: `wheel`
- Sudo access successfully verified.

## 3. Linux Filesystem Navigation

Commands practiced:

```bash
pwd
ls
ls -l
ls -la
ls /
ls /etc
cd
mkdir
touch
cat
file
stat
```

Created a practice directory:

```bash
mkdir ~/linux-day1-practice
cd ~/linux-day1-practice
touch notes.txt
echo "Linux Day 1 -Filesystem Navigation Practice" > notes.txt
cat notes.txt
```

Verified the file's type, ownership, permissions, and metadata.

File permissions: `0644` (`-rw-r--r--`).

## 4. Network Configuration

Commands used:

```bash
ip addr
ip route
nmcli device status
nmcli connection show --active
nslookup google.com
```

Verified network configuration:

- Interface: `ens33`
- IPv4 address: `192.168.114.20/24`
- Default gateway: `192.168.114.2`
- DNS server: `192.168.114.2`
- Network connection: Connected

Connectivity tests:

```bash
ping -c 4 192.168.114.2
ping -c 4 8.8.8.8
ping -c 4 google.com
```

All three tests succeeded with 0% packet loss.

DNS resolution using `nslookup google.com` also succeeded.

## 5. System Resource Monitoring

Commands used:

```bash
uptime
who
free -h
top
lscpu
df -h
lsblk -f
```

Verified system resources:

| Resource | Result |
|---|---|
| Virtual CPU | 1 |
| CPU model reported | Intel Core i5-8265U |
| RAM | 1.6 GiB |
| Swap | 2.0 GiB |
| Root filesystem | 16 GB |
| Root filesystem usage | 46% |
| Boot filesystem usage | 48% |

The CentOS installation ISO was mounted at `/run/media/dogo/CentOS-Stream-10-BaseOS-x86_64` and reported 100% usage.

## 6. Package Management and Environment

Commands used:

```bash
dnf --version
dnf check-update
rpm -q kernel-core
rpm -qa | wc -l
printenv HOME USER SHELL PATH
```

Verified:

- DNF version: 4.20.0
- RPM version: 4.19.1.1
- Installed RPM package count: 1,412
- Home directory: `/home/dogo`
- User: `dogo`
- Shell: `/bin/bash`

Repository metadata was retrieved using `dnf check-update`. The final package update status was not captured, and no package updates were performed.

## 7. Key Skills Practiced

- Linux command-line navigation.
- Filesystem structure and directory management.
- File creation and inspection.
- Linux user and group identification.
- Sudo privilege verification.
- CPU, RAM, and disk monitoring.
- Network interface and routing inspection.
- DNS and connectivity troubleshooting.
- RPM and DNF package management fundamentals.
- Linux environment variables.

## Lab Outcome
The CentOS Stream 10 environment was inspected without making unnecessary configuration changes. Network connectivity, DNS resolution, sudo access, filesystem navigation, and system resource inspection were successfully verified.

