# Week 20 Day 4 – SIEM Alert Triage & Incident Investigation

## Lab Overview

**Course:** Job Ready IT & Cybersecurity Homelab  
**Week:** 20 – SOC Analyst & SIEM  
**Day:** 4  
**Lab ID:** SOC-2004  
**Platform:** Windows 11 – WIN-11-PC1  
**Environment:** homelab.local

## Objectives

- Search Windows Security logs for security-related events.
- Identify failed logons, account lockouts, and account-management activity.
- Investigate privileged logon events.
- Correlate authentication events using Logon IDs.
- Distinguish expected system activity from potential security incidents.
- Practice Tier 1 SOC alert triage and escalation.

## Lab Environment

| Component | Configuration |
|---|---|
| Windows client | WIN-11-PC1 |
| Operating system | Windows 11 |
| Domain | homelab.local |
| Domain controller | WINSERV22 |
| Client IP | 192.168.114.11 |
| Tools | Windows PowerShell, Event Viewer, Security Event Log |

No SIEM software was installed, and no system security settings were changed.

## Task 1 – Security Event Searching

Searched the Windows Security log for the following event IDs over the previous seven days:

| Event ID | Description | Result |
|---|---|---|
| 4625 | Failed logon | No matching events |
| 4740 | Account lockout | No matching events |
| 4720 | User account created | No matching events |
| 4732 | Member added to security-enabled local group | No matching events |
| 4672 | Special privileges assigned to a new logon | Events found |

**Important:** These results apply only to the searched Security log on WIN-11-PC1 and the specified time window. They do not establish that these events never occurred elsewhere in the domain.

### PowerShell search example

```powershell
$start = (Get-Date).AddDays(-7)

Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4672
    StartTime = $start
} -MaxEvents 10 |
Select-Object TimeCreated, Id, ProviderName
```

## Task 2 – Investigating Event ID 4672

Event ID 4672 records special privileges assigned to a new logon.

One inspected event showed:

| Field | Observed value |
|---|---|
| Time | January 2, 2027, 2:35:46 AM |
| Account | SYSTEM |
| Domain | NT AUTHORITY |
| Security ID | S-1-5-18 |
| Logon ID | 0x3E7 |

The event included privileges such as:

- SeBackupPrivilege
- SeRestorePrivilege
- SeDebugPrivilege
- SeSecurityPrivilege
- SeTakeOwnershipPrivilege
- SeLoadDriverPrivilege
- SeImpersonatePrivilege

These are powerful Windows privileges. Their assignment to SYSTEM is consistent with normal operating-system activity and does not independently indicate compromise.

## Task 3 – Correlating Events 4624 and 4672

Searched for successful logon events (4624) within the relevant time window and compared their Logon IDs with Event ID 4672.

### Correlation results

| Time | Event ID | Account | Logon Type | Logon ID |
|---|---:|---|---:|---|
| 2:35:30 AM | 4624 | SYSTEM | 5 | 0x3e7 |
| 2:35:46 AM | 4624 | SYSTEM | 5 | 0x3e7 |
| 2:35:46 AM | 4672 | SYSTEM | — | 0x3e7 |

**Process identified:**

```text
C:\Windows\System32\services.exe
```

### Correlation analysis

- Event 4624 records successful authentication.
- Logon Type 5 indicates a Windows service logon.
- Event 4672 records special privileges assigned to the logon.
- All three records contain the same Logon ID: `0x3e7`.
- Both 4624 records identify SYSTEM and services.exe.

**SOC finding:** The matching Logon ID establishes that the events refer to the same logon session. The observed activity is consistent with normal Windows service activity under SYSTEM. No evidence of unauthorized access was established by these events alone.

### PowerShell correlation command

```powershell
$start = Get-Date '1/2/2027 2:35:30 AM'
$end   = Get-Date '1/2/2027 2:36:00 AM'

Get-WinEvent -FilterHashtable @{
    LogName   = 'Security'
    Id        = 4624
    StartTime = $start
    EndTime   = $end
} | ForEach-Object {
    $event = $_
    $xml = [xml]$event.ToXml()
    $data = @{}

    foreach ($item in $xml.Event.EventData.Data) {
        $data[$item.Name] = $item.'#text'
    }

    [PSCustomObject]@{
        TimeCreated = $event.TimeCreated
        Account     = $data['TargetUserName']
        Domain      = $data['TargetDomainName']
        LogonType   = $data['LogonType']
        LogonID     = $data['TargetLogonId']
        Process     = $data['ProcessName']
    }
}
```

## Task 4 – SOC Alert Triage Scenario

### Scenario

An SIEM generates an alert containing:

- 12 failed logon attempts against one employee account.
- One successful logon following the failures.
- An unfamiliar source IP address.
- A standard employee account rather than an administrator account.

### My Tier 1 investigation response

My first step would be to investigate whether the failed logon attempts were honest mistakes by the employee.

Next, I would investigate the source IP address and determine whether its approximate geolocation and network information were consistent with the employee's expected access patterns.

### Additional investigation steps

1. Review the timestamps and frequency of failed attempts.
2. Verify the activity with the employee through an approved communication channel.
3. Examine IP ownership, reputation, and possible VPN or proxy use.
4. Investigate activity performed after the successful login.
5. Document findings and escalate suspicious activity according to the organization's incident-response procedures.

**Security consideration:** IP geolocation does not conclusively establish a user's physical location.

## Key SOC Concepts Practiced

- Security Event Log investigation
- Event ID 4624 – Successful logon
- Event ID 4625 – Failed logon
- Event ID 4672 – Special privileges assigned
- Event ID 4720 – User account created
- Event ID 4732 – Member added to security-enabled local group
- Event ID 4740 – Account locked out
- Logon Type 5 – Service logon
- Logon ID correlation
- Alert triage and escalation
- False-positive assessment

## Lab Conclusion

This lab provided practical experience investigating Windows Security events and correlating authentication records with privilege assignments.

The investigation demonstrated that privileged events must be evaluated in context rather than automatically treated as malicious.

Matching Logon IDs, account identities, logon types, timestamps, and process information helped establish that the inspected events were consistent with Windows service activity under SYSTEM.

The SOC scenario also reinforced the importance of verifying user activity, investigating source IP addresses, examining post-authentication behavior, documenting evidence, and escalating suspicious findings.
