# Week 18 – Day 7: Linux Troubleshooting and Practical Assessment

## Lab Information

- **Week:** 18
- **Day:** 7
- **Lab ID:** IN-1807
- **Topic:** Linux Troubleshooting and Practical Assessment
- **Operating System:** CentOS Stream 10 (Coughlan)
- **Environment:** VMware Workstation
- **User Account:** `dogo`
- **Hostname:** `localhost.localdomain`
- **Network Interface:** `ens33`
- **IPv4 Address:** `192.168.114.20/24`

---

## 1. Lab Objectives

The objectives of this lab were to:

- Investigate Linux system health and resource utilization.
- Identify failed systemd units.
- Review system logs and interpret error messages.
- Inspect disk partitions, filesystems, and available storage.
- Troubleshoot network connectivity and DNS resolution.
- Diagnose Linux file permission and ownership issues.
- Verify users, groups, and ACL configurations.
- Inspect SSH service and firewall access.
- Apply troubleshooting techniques to practical scenarios.

## 2. System Health and Resource Utilization

### Check system status

Command:

```bash
systemctl is-system-running
```

Result:

```text
degraded
```

The system reported a degraded state because one systemd unit had failed.

### Identify failed services and units

Command:

```bash
systemctl --failed
```

Result:

```text
run-vmblock\x2dfuse.mount
```

The failed unit was identified as:

**VMware vmblock Fuse Mount**

### Inspect the failed unit

Command:

```bash
systemctl status 'run-vmblock\x2dfuse.mount' --no-pager
```

Findings:

- Unit state: Failed.
- Result: Exit-code.
- Mount point: `/run/vmblock-fuse`.
- Mount helper: `vmware-vmblock-fuse`.
- Mount process exit status: 32.

The mount operation reported a filesystem type, option, superblock, helper, or other mount-related error.

### Additional investigation

Commands used:

```bash
ls -l /dev/fuse
command -v vmware-vmblock-fuse
rpm -qa | grep -i open-vm-tools
ls -ld /run/vmblock-fuse
findmnt /run/vmblock-fuse
systemctl is-active vmtoolsd
```

Findings:

- The FUSE device existed.
- The VMware vmblock helper executable was present.
- Both `open-vm-tools` and `open-vm-tools-desktop` were installed.
- The mount-point directory existed.
- The mount point was not mounted.
- `vmtoolsd` was active.

**Troubleshooting conclusion:** The exact root cause of the VMware vmblock mount failure could not be established. The issue was documented without making unverified configuration changes.

## 3. Memory and CPU Utilization

Commands:

```bash
free -h
uptime
ps aux --sort=-%mem | head -10
```

### Memory observations

| Resource | Observed value |
|---|---:|
| Total RAM | 1.6 GiB |
| Used RAM | 1.0 GiB |
| Free RAM | 172 MiB |
| Available RAM | 603 MiB |
| Total swap | 2.0 GiB |
| Used swap | 398 MiB |

The system had approximately 603 MiB of available memory at the time of inspection.

Swap usage alone does not establish active memory pressure.

### CPU and load observations

The uptime command reported:

```text
load average: 0.06, 0.03, 0.01
```

The VM had one virtual CPU. The load averages indicated a relatively light workload during the observation period.

The largest visible memory consumers included GNOME Shell, Ptyxis Terminal, and VMware Tools processes.

## 4. Disk and Filesystem Troubleshooting

Commands:

```bash
df -h
lsblk -f
```

### Disk capacity

| Filesystem | Size | Used | Available | Usage |
|---|---:|---:|---:|---:|
| Root `/` | 16 GB | 7.2 GB | 8.8 GB | 46% |
| `/boot` | 2.0 GB | 990 MB | 995 MB | 50% |

The root filesystem had sufficient available storage.

### Filesystem layout

| Device | Filesystem | Purpose |
|---|---|---|
| `/dev/sda2` | XFS | Boot partition |
| `/dev/sda3` | LVM2 | Physical volume |
| `cs-root` | XFS | Root filesystem |
| `cs-swap` | Swap | Virtual memory |

The storage layout showed an XFS root filesystem managed through LVM.

No filesystem capacity issue was identified.

## 5. System Log Investigation

Command:

```bash
sudo journalctl -b -p err --no-pager -n 20
```

Messages included:

- TDX not supported by the host platform.
- Warnings about unmaintained kernel drivers.
- SMBus Host Controller not enabled.
- VMware vmblock mount failure.
- ALSA audio configuration error.
- Missing `/dev/kvm`.
- GNOME keyring and application session startup errors.

These messages were reviewed as part of system troubleshooting.

Not every error-priority journal entry represents a critical system failure. Their individual causes and operational impact were not all established.

The VMware vmblock mount failure remained the only failed systemd unit identified by `systemctl --failed`.

## 6. Linux Network Troubleshooting

### Inspect network interfaces

Command:

```bash
ip -br addr
```

Observed output:

```text
lo      UNKNOWN  127.0.0.1/8 ::1/128
ens33   UP       192.168.114.20/24 fe80::20c:29ff:fe48:bddf/64
```

The `ens33` interface was active and had the expected IPv4 address.

### Inspect routing table

Command:

```bash
ip route
```

Observed output:

```text
default via 192.168.114.2 dev ens33 proto dhcp src 192.168.114.20 metric 100
192.168.114.0/24 dev ens33 proto kernel scope link src 192.168.114.20 metric 100
```

The default gateway was `192.168.114.2`.

### Test gateway connectivity

Command:

```bash
ping -c 4 192.168.114.2
```

Result:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 0.377 ms

Gateway connectivity was successful.

### Test external IP connectivity

Command:

```bash
ping -c 4 8.8.8.8
```

Result:

- Packets transmitted: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 24.669 ms

External IP connectivity was successful.

### Test DNS resolution

Command:

```bash
getent hosts google.com
```

The system successfully resolved `google.com` to multiple IPv6 addresses.

**Network troubleshooting conclusion:** The interface, default route, gateway connectivity, external IP connectivity, and DNS resolution were functioning during the tests.

## 7. Linux File Permissions and Ownership

Inspected the shared directory:

```bash
ls -ld ~/linux-day3-practice/shared
```

Observed:

```text
drwxrwsr-x. 2 dogo it_support_lab 58 Dec 16 07:50 shared
```

The directory had:

- Owner: `dogo`
- Group: `it_support_lab`
- Permissions: `2775`
- Setgid bit enabled.

### Inspect shared files

Command:

```bash
ls -l ~/linux-day3-practice/shared
```

Observed:

```text
-rw-rw-r--. 1 linuxuser1 it_support_lab 32 linuxuser1-created.txt
-rw-rw-r--. 1 dogo       it_support_lab 40 team-notes.txt
```

Both files had group ownership `it_support_lab` and permissions `664`.

### Test access as another user

Command:

```bash
sudo -u linuxuser1 cat ~/linux-day3-practice/shared/team-notes.txt
```

Result:

```text
shared filetested by linuxuser1
```

The test confirmed that `linuxuser1` could successfully read the shared file.

### Inspect ACL configuration

Command:

```bash
getfacl /home/dogo
```

Observed ACL:

```text
user::rwx
user:linuxuser1:--x
group::---
mask::--x
other::---
```

The named-user ACL provided `linuxuser1` with execute-only directory traversal access.

This allowed the user to access the known shared-file path without granting general access to list the contents of `/home/dogo`.

## 8. Linux User and Group Verification

### Inspect user identity

Command:

```bash
id linuxuser1
```

Result:

```text
uid=1001(linuxuser1) gid=1001(linuxuser1) groups=1001(linuxuser1),1002(it_support_lab)
```

The account had:

- UID: 1001
- Primary group: `linuxuser1`
- Supplementary group: `it_support_lab`

### Verify group database

Command:

```bash
getent group it_support_lab
```

Result:

```text
it_support_lab:x:1002:linuxuser1
```

The group database confirmed that `linuxuser1` was a member of `it_support_lab`.

## 9. SSH Service and Firewall Troubleshooting

### Check SSH service

Command:

```bash
systemctl is-active sshd
```

Result:

```text
active
```

The SSH daemon was running.

### Check firewall services

Command:

```bash
sudo firewall-cmd --list-services
```

Result:

```text
cockpit dhcpv6-client ssh
```

The active firewall zone allowed the SSH service.

Additional SSH configuration and public-key authentication testing had already been completed during Week 18 Day 6.

The following had been verified previously:

- SSH listening on TCP port 22.
- SSH daemon enabled and active.
- Public-key authentication successful.
- Private-key authentication worked without entering the Linux account password.

## 10. Practical Troubleshooting Skills

The practical assessment covered common Linux support situations.

### Shared-file access

Learned to investigate:

- File ownership.
- Group membership.
- Directory permissions.
- Setgid inheritance.
- Access Control Lists.

### SSH connection failures

Reviewed checks for:

- User credentials and authentication method.
- SSH service state.
- SSH automatic startup configuration.
- Firewall access.
- Listening ports.
- SSH journal logs.

### Disk space problems

Practiced identifying a full filesystem and investigating:

- Large directories.
- Large files.
- Temporary files.
- Application caches.
- System logs.
- Deleted files still held open by processes.

### Service failures

Reviewed the difference between:

```bash
systemctl is-active example.service
systemctl is-enabled example.service
systemctl status example.service
sudo journalctl -u example.service --no-pager -n 30
```

These commands help distinguish service runtime state, automatic startup configuration, service status, and failure details.

### DNS troubleshooting

Reviewed:

```bash
cat /etc/resolv.conf
getent hosts google.com
nslookup google.com
```

These commands help investigate DNS resolver configuration and hostname resolution.

## 11. Lab Summary

The troubleshooting assessment successfully verified several important areas of the CentOS Stream 10 environment.

| Area | Result |
|---|---|
| System resource utilization | Inspected |
| Disk capacity | Healthy |
| Filesystem layout | Verified |
| System logs | Reviewed |
| VMware vmblock mount | Failed; root cause unresolved |
| Network interface | Healthy |
| Default gateway | Successful |
| External IP connectivity | Successful |
| DNS resolution | Successful |
| Shared directory permissions | Verified |
| Shared file access | Successful |
| User and group membership | Verified |
| ACL configuration | Verified |
| SSH service | Active |
| SSH firewall access | Allowed |

## 12. Conclusion

Week 18 Day 7 completed the Linux and Server Administration training sequence.

The lab reinforced practical troubleshooting techniques involving system resources, filesystems, systemd services, journal logs, networking, DNS, Linux permissions, ACLs, user administration, and SSH.

The VMware vmblock Fuse Mount failure remained unresolved and was documented without making unverified system changes.

No unnecessary service, firewall, network, filesystem, or user-account modifications were performed during this assessment.

