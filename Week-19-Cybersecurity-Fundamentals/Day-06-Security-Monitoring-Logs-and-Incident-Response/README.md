# Week 19 – Day 6: Security Monitoring, Logs and Incident Response

**Lab ID:** CY-1906  
**Environment:** CentOS Stream 10, Windows 11 Pro N, Windows Server 2022  
**Date:** December 22, 2026  
**Status:** Completed

## 1. Lab Objectives

- Understand security monitoring and log analysis.
- Inspect Linux authentication and system logs.
- Investigate Windows Security Event Logs.
- Identify successful and failed authentication events.
- Review Active Directory account status.
- Apply incident response and escalation procedures.

## 2. Linux Security Monitoring

### SSH Service Verification

Command:

```bash
sudo systemctl is-active sshd
```

Result:

- SSH service: `active`
- SSH journal inspection over the previous 24 hours returned no entries.

### System Warning Analysis

Command:

```bash
sudo journalctl -p warning..alert -n 20 --no-pager
```

Observed messages included:

- Repeated systemd-logind audit-session notices.
- Chrony forward time jump warnings.
- Temporary NTP synchronization failures.
- GNOME input-engine error.
- Kernel high-resolution timer interrupt warning.

These messages were reviewed as monitoring observations. No malicious activity was established.

### Time Synchronization Verification

Command:

```bash
chronyc tracking
```

Results:

- Reference source: `time.ecansol.net`
- Stratum: 2
- System time: approximately 0.000000082 seconds fast.
- Leap status: Normal.
- Current time synchronization was healthy.

### Authentication Log Review

Command:

```bash
sudo tail -n 20 /var/log/secure
```

Observed:

- GDM login-keyring activity.
- A local SSH connection closure.
- Authorized sudo activity by `dogo`.
- Administrative journal and service inspection commands.

Failed authentication search:

```bash
sudo grep -iE 'failed password|invalid user|authentication failure' /var/log/secure
```

No matching failed-authentication records were found in the displayed log content.

Successful SSH authentication search:

```bash
sudo grep -iE 'Accepted publickey|Accepted password' /var/log/secure
```

No matching successful SSH authentication records were found in the displayed log content.

**Finding:** The inspected authentication log did not provide matching SSH success or failure records. This does not establish that no SSH activity occurred.

## 3. Windows Security Event Monitoring

Windows Security logs were inspected using PowerShell and `Get-WinEvent`.

### Event ID 4624 – Successful Logons

Command:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4624,4625
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName, Message
```

The displayed results contained ten successful logon events.

The most recent detailed event examined showed:

- Event ID: 4624
- Account: `NT AUTHORITY\SYSTEM`
- Logon Type: 5
- Process: `C:\Windows\System32\services.exe`
- Authentication package: Negotiate.

**Finding:** This event was consistent with a Windows service logon.

### Event ID 4625 – Failed Logons

A review of failed logon events identified nine records in the subsequent timestamp query.

The detailed December 16 event showed:

| Field | Result |
|---|---|
| Account | LabUser01 |
| Domain | HOMELAB |
| Logon Type | 2 |
| Failure reason | Unknown username or bad password |
| Status | 0xC000006D |
| Substatus | 0xC000006A |
| Process | svchost.exe |
| Source address | 127.0.0.1 |

**Finding:** The examined event was consistent with a local interactive authentication failure caused by an incorrect password.

The timestamps showed multiple failures close together on December 13, 2026, and another failure on December 16, 2026.

The events required investigation, but they did not establish an external attack or brute-force activity.

## 4. Active Directory Account Review

Account inspected: `LabUser01`

Command executed on Windows Server 2022:

```powershell
Get-ADUser LabUser01 -Properties Enabled,LockedOut,PasswordExpired |
Select-Object SamAccountName,Enabled,LockedOut,PasswordExpired
```

Verified results:

| Attribute | Result |
|---|---|
| SamAccountName | LabUser01 |
| Enabled | True |
| LockedOut | False |
| PasswordExpired | False |

**Finding:** The account was enabled, not locked out, and its password was not expired at the time of inspection.

No account changes or password resets were performed.

## 5. Incident Response Exercise

A simulated scenario involved repeated failed logons followed by a successful login from an unfamiliar IP address.

The recommended junior SOC analyst response was:

1. Investigate the source IP, affected account, timestamps and surrounding authentication activity.
2. Follow company incident response procedures and authorized containment requirements.
3. Preserve evidence, document observations and actions, and escalate to the appropriate senior analyst or incident response team.

### Incident Response Lifecycle

- Preparation
- Identification
- Containment
- Eradication
- Recovery
- Lessons learned

## 6. Skills Practiced

- Linux journal and authentication log inspection.
- SSH service monitoring.
- Chrony time synchronization verification.
- Windows Security Event Log analysis.
- Successful and failed logon investigation.
- Event correlation and timeline analysis.
- Active Directory account status verification.
- Incident response documentation and escalation.

## 7. Lab Conclusion

Completed a practical security monitoring and incident response exercise across Linux and Windows environments.

Identified normal service logon activity, reviewed failed authentication events, examined Linux system warnings, and verified the status of a domain user account.

The investigation reinforced the importance of correlating timestamps, account details, source addresses and surrounding system activity before declaring an incident.

**No security configuration changes, account modifications, or remediation actions were performed during this lab.**
