# Week 20 – Day 2: Log Collection & Event Sources

## Lab Information
- **Course:** Job Ready IT & Cybersecurity Homelab
- **Week:** 20 – SOC Analyst & SIEM
- **Day:** 2
- **Lab ID:** SOC-2002
- **Topic:** Log Collection & Event Sources
- **Status:** Completed

## 1. Lab Objectives

- Identify common Windows and Linux log sources.
- Retrieve Windows Security events using PowerShell.
- Understand important Windows Event IDs.
- Inspect Linux authentication logs.
- Analyze Linux system journal warnings.
- Understand timestamps and event correlation.
- Develop Tier 1 SOC investigation skills.

## 2. Lab Environment

| System | Operating System | Hostname | IP Address |
|---|---|---|---|
| Windows Client | Windows 11 | WIN-11-PC1 | 192.168.114.11 |
| Domain Controller | Windows Server 2022 | WINSERV22 | 192.168.114.12 |
| Linux VM | CentOS Stream 10 | localhost.localdomain | 192.168.114.20 |

Domain: `homelab.local`

## 3. Windows Security Event Collection

Used PowerShell `Get-WinEvent` to retrieve Security log records.

Command:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 5 |
Select-Object TimeCreated,Id,ProviderName
```

### Event ID 4624 – Successful Logon

Retrieved five successful logon events.

Inspected one event in detail:

| Field | Observed Value |
|---|---|
| Event ID | 4624 |
| Logon Type | 5 |
| Account | NT AUTHORITY\SYSTEM |
| Subject Account | WIN-11-PC1$ |
| Process | services.exe |
| Source IP | Not recorded |

**Analysis:**

Logon Type 5 represents a service logon. The event was consistent with a Windows service operating under the SYSTEM account.

This was not evidence of an external attacker or interactive user login.

### Event ID 4625 – Failed Logon

Command:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 |
Select-Object TimeCreated,Id,ProviderName
```

Result:

No matching events were found in the current Security log.

**Analysis:** This does not establish that failed logons have never occurred. It only describes the records available when the query was performed.

## 4. Windows System Event Collection

Command:

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'} -MaxEvents 5 |
Select-Object TimeCreated,Id,ProviderName
```

Observed events:

| Event ID | Provider | Description |
|---|---|---|
| 35 | Microsoft-Windows-Time-Service | Time synchronization activity |
| 37 | Microsoft-Windows-Time-Service | Time source information |
| 138 | Microsoft-Windows-Time-Service | Time-service activity |
| 7040 | Service Control Manager | Service startup-type change |
| 19 | WindowsUpdateClient | Successful Windows Update installation |

### Event ID 7040 – BITS Service Configuration Change

Observed message:

`The start type of the Background Intelligent Transfer Service service was changed from auto start to demand start.`

| Field | Result |
|---|---|
| Service | Background Intelligent Transfer Service (BITS) |
| Previous startup type | Automatic |
| New startup type | Manual (demand start) |
| Timestamp | December 29, 2026, 6:08:55 AM |

**Analysis:**

BITS is a legitimate Windows service used for background file transfers.

An unexpected startup-type change deserves investigation. The event alone does not identify who or what initiated the change or establish malicious activity.

### Event ID 19 – Microsoft Defender Update

Observed successful installation:

- Update: Security Intelligence Update for Microsoft Defender Antivirus
- KB: KB2267602
- Version: 1.469.17.0
- Timestamp: December 29, 2026, 6:04:52 AM
- Result: Installation Successful

**Analysis:**

This confirmed successful installation of a Defender security intelligence update. It did not independently establish that all endpoint security protections were enabled.

## 5. Linux Authentication Log Collection

Inspected `/var/log/secure`:

```bash
sudo tail -n 10 /var/log/secure
```

Observed activity:

- GDM authentication and session activity.
- Graphical session opened for user `dogo`.
- Linux user UID 1000.
- GNOME keyring initialization and unlock.
- GDM login environment session closed.
- Sudo command executed by `dogo`.

Example administrative activity:

```text
COMMAND=/bin/tail -n 10 /var/log/secure
```

**Analysis:**

The records were consistent with a local graphical login and subsequent administrative log inspection using sudo.

The GNOME keyring warning did not independently establish a security incident.

## 6. Linux System Journal Analysis

Command:

```bash
sudo journalctl -p warning..alert -n 10 --no-pager
```

Observed warnings:

| Event | Analysis |
|---|---|
| DNS resolution failures | PackageKit could not resolve CentOS mirror hostname |
| DNF makecache failure | Repository metadata refresh failed |
| Chrony forward time jump | System clock experienced a time jump |
| GNOME VSYNC warning | Desktop graphics timing warning |
| systemd-logind session warning | Existing session ID reused by a new audit session |

### DNS Resolution Investigation

The journal contained errors involving:

`mirrors.centos.org`

The error indicated that the hostname could not be resolved at the time of the failed repository refresh.

Tested DNS resolution:

```bash
getent hosts mirrors.centos.org
```

Result:

Multiple IPv6 addresses were returned for the mirror hostname.

Tested external IPv4 connectivity:

```bash
ping -c 4 8.8.8.8
```

Results:

| Measurement | Result |
|---|---:|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0% |
| Average latency | 26.358 ms |

**Analysis:**

DNS resolution and external IPv4 connectivity were working when tested. The original repository DNS failure appeared intermittent or had recovered. Its original cause was not established.

No network configuration changes were made.

## 7. SOC Analyst Concepts

### Important Windows Event IDs

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Logoff |
| 4648 | Explicit credentials used |
| 4720 | User account created |
| 4722 | User account enabled |
| 4725 | User account disabled |
| 4732 | Member added to security-enabled local group |
| 7040 | Service startup type changed |

### Common Log Sources

**Windows**
- Security log
- System log
- Application log
- Windows Defender logs
- Windows Update logs

**Linux**
- `/var/log/secure`
- `journalctl`
- systemd service logs
- Authentication and sudo records

**Network**
- Firewall logs
- DNS records
- Network connection records

## 8. Practical SOC Investigation Exercise

### Scenario

A SIEM reports:
- Multiple failed login attempts on a Windows workstation.
- A successful SYSTEM service logon.
- A Windows service startup-type change.
- Linux repository DNS failures.
- External connectivity currently succeeds.

### Analyst Response

Prioritized investigation of Linux repository DNS failures to establish whether the issue was isolated to the VM or part of a wider internet outage.

Next, prioritized investigation of the Windows service startup-type change to determine whether it was authorized or potentially malicious.

### Assessment Feedback

Demonstrated understanding of:

- Log collection and event identification.
- Windows Event ID interpretation.
- Linux authentication monitoring.
- DNS and network troubleshooting.
- Service configuration monitoring.
- Event correlation and investigation prioritization.

## 9. Lab Completion Summary

**Completed practical exercises:**
- Retrieved Windows Security events.
- Inspected a successful SYSTEM service logon.
- Queried failed logon events.
- Retrieved Windows System events.
- Investigated a BITS startup-type change.
- Verified a successful Microsoft Defender intelligence update.
- Inspected Linux authentication logs.
- Reviewed Linux journal warnings.
- Investigated DNS resolution and external connectivity.

**System changes:** None. This lab focused on observation, log collection, and investigation.

## 10. Key Takeaways

1. Successful logons are not automatically suspicious.
2. Failed logon events require account, source, and timestamp investigation.
3. Unexpected service configuration changes deserve attention.
4. Linux authentication logs provide valuable evidence of user and administrative activity.
5. DNS failures can affect security updates and repository access.
6. Accurate timestamps are important for event correlation.
7. A Tier 1 SOC analyst should document findings and escalate suspicious activity according to organizational procedures.
