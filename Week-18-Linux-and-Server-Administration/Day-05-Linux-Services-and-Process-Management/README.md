# Week 18 – Day 5: Linux Services and Process Management

## Lab Information

- **Week:** 18
- **Day:** 5
- **Lab ID:** IN-1805
- **Operating System:** CentOS Stream 10 (Coughlan)
- **Virtualization:** VMware Workstation
- **Linux User:** `dogo`
- **Hostname:** `localhost.localdomain`
- **Network Interface:** `ens33`
- **IP Address:** `192.168.114.20/24`

## Objectives

The purpose of this lab was to develop practical Linux administration skills involving:

- Understanding systemd and Linux services.
- Checking service status and startup configuration.
- Understanding service activation and dependencies.
- Identifying and inspecting running processes.
- Understanding process IDs and parent-child relationships.
- Monitoring CPU and memory usage.
- Managing processes using Linux signals.
- Reviewing system and service logs with `journalctl`.
- Identifying and interpreting service failures and system warnings.

---

## 1. Understanding systemd

Checked the installed systemd version:

```bash
systemctl --version
```

**Result:** systemd version 257 (release 257-41.el10).

Checked the overall system state:

```bash
systemctl is-system-running
```

**Result:** `degraded`

This indicated that at least one systemd unit had failed.

Listed failed units:

```bash
systemctl --failed
```

**Result:** One failed unit was identified:

```text
run-vmblock\x2dfuse.mount
```

Description: VMware vmblock Fuse Mount.

The failure was investigated using service status, journal logs, kernel messages, and package information. The root cause was not established.

---

## 2. Inspecting Running Services

Listed currently running services:

```bash
systemctl list-units --type=service --state=running
```

The system showed 38 running services in the captured output.

Examples included:

- `NetworkManager`
- `firewalld`
- `sshd`
- `chronyd`
- `rsyslog`
- `crond`
- `vmtoolsd`
- `systemd-journald`

Checked the SSH service:

```bash
systemctl status sshd
```

Verified:

- Service loaded.
- Service enabled.
- Service active and running.
- Main PID: 1125.
- Listening on IPv4 and IPv6 port 22.

Additional checks:

```bash
systemctl is-active sshd
systemctl is-enabled sshd
```

Results:

```text
active
enabled
```

This confirmed that SSH was running and configured to start automatically at boot.

---

## 3. Inspecting Time Synchronization

Checked Chrony:

```bash
systemctl status chronyd
```

The service was active and enabled.

Checked synchronization details:

```bash
chronyc tracking
```

Observed:

- Stratum: 3
- Leap status: Normal
- System time approximately 0.369 milliseconds fast of NTP time.
- A valid reference time source was selected.

Earlier journal entries showed a forward time jump and a temporary synchronization issue:

```text
Forward time jump detected!
Can't synchronise: no selectable sources
```

The subsequent tracking results indicated that synchronization had recovered.

---

## 4. Inspecting Firewall Services

Checked firewall status:

```bash
systemctl is-active firewalld
systemctl is-enabled firewalld
sudo firewall-cmd --state
```

Results:

```text
active
enabled
running
```

Identified active firewall zones:

```bash
sudo firewall-cmd --get-active-zones
```

Observed:

- Active zone: `public`
- Interface: `ens33`

Inspected the active zone:

```bash
sudo firewall-cmd --list-all
```

Observed configuration:

- Zone: public
- Interface: ens33
- Allowed services: cockpit, dhcpv6-client, ssh
- No additional individual ports listed.
- Masquerading: no
- Forwarding: yes
- No rich rules configured.

No firewall settings were changed.

---

## 5. Understanding Enabled and Disabled Services

Inspected the CUPS printing service:

```bash
systemctl status cups --no-pager
```

Observed:

- Service: `cups.service`
- Active: running
- Enabled: yes
- Main PID: 1122
- Memory usage: approximately 2.5 MB.

Checked its runtime state:

```bash
systemctl is-active cups
```

Result:

```text
active
```

Checked its boot configuration:

```bash
systemctl is-enabled cups
```

Result:

```text
enabled
```

Inspected the CUPS browsing service:

```bash
systemctl is-enabled cups-browsed
```

Result:

```text
disabled
```

Checked its runtime state:

```bash
systemctl is-active cups-browsed
```

Result:

```text
inactive
```

### Important distinction

- **Active:** The service is currently running.
- **Inactive:** The service is currently stopped.
- **Enabled:** Configured to start automatically.
- **Disabled:** Not configured to start automatically.

A disabled service can still be started manually or activated through another systemd unit.

---

## 6. Understanding Service Management Commands

Reviewed the common systemd service-management commands:

| Command | Purpose |
|---|---|
| `systemctl status SERVICE` | Display service status |
| `systemctl start SERVICE` | Start a service |
| `systemctl stop SERVICE` | Stop a service |
| `systemctl restart SERVICE` | Restart a service |
| `systemctl enable SERVICE` | Enable automatic startup |
| `systemctl disable SERVICE` | Disable automatic startup |
| `systemctl is-active SERVICE` | Check runtime state |
| `systemctl is-enabled SERVICE` | Check startup configuration |

No unnecessary service changes were made during this exercise.

---

## 7. Inspecting Running Processes

Listed running processes:

```bash
ps aux
```

Inspected the SSH process:

```bash
ps -p 1125 -f
```

Observed:

- PID: 1125
- PPID: 1
- User: root
- Command: sshd

Listed SSH processes:

```bash
pgrep -a sshd
```

Observed the SSH listener process with PID 1125.

### Process hierarchy

Executed:

```bash
ps -ef --forest
```

This displayed processes in a parent-child hierarchy.

Important process concepts:

- **PID:** Unique process identifier.
- **PPID:** Parent process identifier.
- **UID:** User running the process.
- **CMD:** Command or executable associated with the process.

PID 1 represents systemd, the system's main service manager. The SSH daemon's PPID of 1 confirmed that systemd was its parent.

Inspected selected SSH process details:

```bash
ps -p 1125 -o pid,ppid,user,%cpu,%mem,stat,cmd
```

Observed:

- PID: 1125
- PPID: 1
- User: root
- CPU: 0.0%
- Memory: 0.3%
- State: Ss

---

## 8. Monitoring CPU and Memory Usage

Used:

```bash
top
```

The captured session showed:

- 264 total tasks.
- 1 running task.
- 263 sleeping tasks.
- 0 stopped tasks.
- 0 zombie tasks.

The VM had approximately 1.6 GiB of physical memory and 2 GiB of swap.

Also identified memory-intensive processes using:

```bash
ps aux --sort=-%mem | head -10
```

Examples from the captured output:

| Process | PID | Memory |
|---|---:|---:|
| ptyxis | 7315 | 16.2% |
| gnome-shell | 6515 | 10.4% |
| vmtoolsd | 6689 | 8.7% |
| gnome-software | 6702 | 4.1% |
| firewalld | 1018 | 2.1% |

This exercise demonstrated how to identify processes that consume the most RAM.

---

## 9. Managing Processes with Signals

Created a temporary test process:

```bash
sleep 300 &
```

The process started with PID 9283.

Verified it:

```bash
ps -p 9283 -f
```

Terminated the process:

```bash
kill 9283
```

The shell reported:

```text
Terminated sleep 300
```

Reviewed available signals:

```bash
kill -l
```

### Important signals

- **SIGTERM (15):** Requests graceful process termination.
- **SIGKILL (9):** Forces immediate process termination.

Best practice is to try SIGTERM first and use SIGKILL only when necessary.

---

## 10. Reviewing System Logs with journalctl

Reviewed recent journal entries:

```bash
sudo journalctl -n 15 --no-pager
```

Reviewed SSH-specific logs:

```bash
sudo journalctl -u sshd -n 10 --no-pager
```

The SSH logs confirmed successful service startup and listeners on IPv4 and IPv6 port 22.

Reviewed error-priority messages:

```bash
journalctl -b -p err --no-pager
```

Reviewed warning-priority messages:

```bash
sudo journalctl -b -p warning --no-pager -n 15
```

Observed messages included:

- VMware vmblock mount failure.
- A Chrony forward time jump and temporary synchronization issue.
- systemd-logind session messages.
- Other hardware, virtualization, and desktop-related warnings.

These messages were reviewed as diagnostic information. Their presence alone did not establish that every component was malfunctioning.

---

## 11. VMware vmblock Mount Investigation

Investigated the failed unit:

```bash
systemctl status 'run-vmblock\x2dfuse.mount'
```

Reviewed its journal:

```bash
sudo journalctl -u 'run-vmblock\x2dfuse.mount' --no-pager
```

Checked relevant kernel messages:

```bash
sudo dmesg | grep -iE 'vmblock|fuse|vmware'
```

Verified the helper executable:

```bash
command -v vmware-vmblock-fuse
```

Result:

```text
/usr/bin/vmware-vmblock-fuse
```

Identified its owning package:

```bash
rpm -qf /usr/bin/vmware-vmblock-fuse
```

Result:

```text
open-vm-tools-desktop-13.1.0-1.el10.x86_64
```

Checked the main VMware Tools service:

```bash
systemctl status vmtoolsd
```

Observed:

- `vmtoolsd.service` active and running.
- Service enabled.
- Main PID: 1035.

### Investigation conclusion

The VMware vmblock Fuse Mount remained failed.

The VMware Tools daemon itself was running, and the helper executable was installed. However, the root cause of the mount failure was not established.

No repair or configuration changes were made.

---

## 12. Final Verification

Executed:

```bash
systemctl --failed
```

Final result:

```text
run-vmblock\x2dfuse.mount loaded failed failed VMware vmblock Fuse Mount
```

One failed unit remained.

The main VMware Tools service, SSH, Chrony, and firewalld were running during the lab checks.

---

## Skills Practiced

By completing this lab, I practiced:

- Linux systemd service administration.
- Checking service status and startup configuration.
- Understanding service dependencies and activation.
- Inspecting SSH, Chrony, CUPS, and firewalld.
- Understanding Linux process IDs and parent-child relationships.
- Monitoring CPU and memory consumption.
- Managing processes with Linux signals.
- Reading system and service journal logs.
- Identifying failed services and interpreting warnings.
- Documenting unresolved system issues without assuming a cause.

## Lab Outcome

The core objectives of Linux Services and Process Management were completed through practical command-line exercises on CentOS Stream 10.

The VMware vmblock Fuse Mount failure remained unresolved and was documented for future troubleshooting.

No unnecessary changes were made to critical services, firewall settings, or system configuration.
