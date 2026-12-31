# Week 20 Day 3 – SIEM Searching & Correlation

**Lab ID:** SOC-2003  
**Platform:** Windows 11 Pro N  
**Computer:** WIN-11-PC1  
**Domain:** homelab.local  
**Date:** December 31, 2026  
**Focus:** Security event searching, filtering, analysis, and correlation.

## 1. Lab Objectives

- Search Windows Security logs using PowerShell.
- Identify successful and failed authentication events.
- Understand Windows logon types.
- Correlate events by timestamp, account, and source IP.
- Distinguish normal Windows activity from potentially suspicious behavior.
- Practice SOC analyst investigation and decision-making.

## 2. Environment

| Component | Configuration |
|---|---|
| Windows client | WIN-11-PC1 |
| Windows Server | WINSERV22 |
| Domain | homelab.local |
| Windows client IP | 192.168.114.11 |
| Domain Controller IP | 192.168.114.12 |
| Linux server | CentOS Stream 10 |
| Linux server IP | 192.168.114.20 |

## 3. Searching Windows Security Events

Used PowerShell `Get-WinEvent` to search for Event IDs 4624 and 4625 over the previous 24 hours.

```powershell
$start = (Get-Date).AddHours(-24)

Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4624,4625
    StartTime = $start
} -MaxEvents 30 |
Select-Object TimeCreated, Id, ProviderName
```

### Findings

- Event ID 4624: Successful logon events were found.
- Event ID 4625: No matching failed logon events were returned in the separate 24-hour search.
- The initial results contained 29 successful logon records.

**Interpretation:** No matching failed logons were found in the searched period. This does not establish that failed logons never occurred.

## 4. Understanding Windows Logon Types

Inspected a detailed Event ID 4624 record.

| Field | Observed result |
|---|---|
| Event ID | 4624 |
| Account | SYSTEM |
| Domain | NT AUTHORITY |
| Logon Type | 5 |
| Process | C:\Windows\System32\services.exe |
| Source IP | Not recorded |

This event was consistent with a Windows service logon under the SYSTEM account.

### Logon types investigated

| Logon Type | Description |
|---|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 5 | Service logon |
| 7 | Workstation unlock |
| 11 | CachedInteractive logon |

## 5. Event Correlation and Account Analysis

Examined the 30 most recent successful logons.

All 30 records showed:

- Account: SYSTEM
- Domain: NT AUTHORITY
- Logon Type: 5
- Source IP: Not recorded

A separate search identified four Logon Type 2 events:

- DWM-1: Two events.
- UMFD-1: One event.
- UMFD-0: One event.

These accounts are associated with Windows desktop and font-driver support.

### Network logon investigation

Searched the 100 most recent successful logons for Logon Type 3.

**Result:** No matching Type 3 events were returned in that sample.

## 6. Account Distribution

Grouped the 100 most recent successful logon events by account.

| Account | Events |
|---|---:|
| SYSTEM | 90 |
| dogosalum@yahoo.com | 4 |
| DWM-1 | 2 |
| UMFD-1 | 1 |
| UMFD-0 | 1 |
| LOCAL SERVICE | 1 |
| NETWORK SERVICE | 1 |
| **Total** | **100** |

SYSTEM represented the majority of the examined records.

The other accounts included Windows-managed service and desktop-support accounts, along with the user-associated account.

## 7. User Authentication Investigation

Inspected the four successful logon events associated with the user account.

| Time | Logon Type | Process | Source IP |
|---|---:|---|---|
| 2:07:25 PM | 7 | lsass.exe | Not recorded |
| 2:07:25 PM | 7 | lsass.exe | Not recorded |
| 2:07:25 PM | 11 | svchost.exe | 127.0.0.1 |
| 2:07:25 PM | 11 | svchost.exe | 127.0.0.1 |

### Interpretation

- Type 7 indicates workstation unlock activity.
- Type 11 indicates cached interactive authentication.
- 127.0.0.1 is the local loopback address.
- No external source IP was observed in these four records.

The findings are consistent with local Windows authentication activity. The precise trigger for each event was not established.

## 8. Timeline Correlation

Searched Security events 4624 and 4625 between 2:00 PM and 2:15 PM on December 31, 2026.

Observed:

- First displayed successful logon: 2:07:09 PM.
- Multiple successful logons around 2:07:10 PM.
- Continued successful logon activity through 2:10:23 PM.
- Additional successful logons at 2:12:14 PM and 2:14:56 PM.
- No Event ID 4625 appeared in the returned timeline.

The activity included service and desktop-related logons. The timeline alone does not establish malicious activity.

## 9. SOC Analyst Scenario Assessment

**Scenario:** Twelve failed login attempts followed by one successful login from an unfamiliar IP address involving the same account.

My investigation approach:

1. Investigate the failed attempts and determine whether the user made legitimate login mistakes.
2. Verify the activity with the employee through an approved communication channel.
3. Investigate the unfamiliar IP address and check whether it could be associated with the user's location, travel, VPN, or corporate network.
4. Examine activity after the successful login for unusual resource access or account behavior.
5. Document the findings and escalate according to the organization's incident response procedures.

## 10. Key Lessons Learned

- Event ID 4624 does not automatically indicate a human interactive login.
- Logon Type provides important context about authentication activity.
- SYSTEM and other Windows-managed accounts regularly generate security events.
- Event timestamps can help correlate related activity.
- IP addresses and account names help establish context.
- An unfamiliar IP address requires investigation, not an automatic conclusion of compromise.
- Absence of matching events in a search does not prove that an event never occurred.
- SOC analysts must distinguish observed evidence from assumptions.

## 11. Lab Conclusion

Completed hands-on Windows Security log searches using PowerShell and investigated successful authentication events.

Practiced identifying Windows logon types, grouping events by account, examining source IP information, and correlating activity across a defined timeline.

The examined records were consistent with Windows service activity and local user authentication. No confirmed malicious activity was identified in the investigated records.

