# Week 19 – Day 7: Cybersecurity Practical Assessment

**Lab ID:** CY-1907  
**Program:** Job Ready IT & Cybersecurity Training  
**Environment:** VMware Workstation Homelab  
**Status:** Completed

## 1. Lab Objectives

The objective of this practical assessment was to apply cybersecurity fundamentals across Linux, Windows, and Active Directory environments.

Key objectives:

- Verify Linux security controls.
- Inspect Windows Defender and Windows Firewall.
- Review Active Directory account status and group membership.
- Identify listening network services and potential exposure.
- Investigate Windows failed-logon events.
- Apply incident response principles to a simulated security incident.

## 2. Lab Environment

| System | Operating System | IP Address |
|---|---|---|
| Linux VM | CentOS Stream 10 | 192.168.114.20 |
| Windows Client | Windows 11 | 192.168.114.11 |
| Domain Controller | Windows Server 2022 | 192.168.114.12 |

**Active Directory domain:** homelab.local

## 3. Linux Security Baseline

Verified the following security controls on CentOS Stream 10:

| Security Control | Observed Result |
|---|---|
| SELinux | Enforcing |
| firewalld | Running |
| Active firewall zone | public |
| Network interface | ens33 |
| SSH | Allowed |
| Cockpit | Allowed |
| DHCPv6 client | Allowed |

### Network Listening Services

Inspected listening sockets using:

```bash
sudo ss -tulpen
```

Observed services:

| Port | Service | Exposure |
|---|---|---|
| TCP 22 | SSH | All interfaces |
| TCP 9090 | Cockpit | All interfaces |
| UDP 5353 | Avahi | All interfaces |
| UDP 323 | Chrony | Loopback |
| TCP 631 | CUPS | Loopback |

**Security observation:** SSH and Cockpit are management services listening on all interfaces. Their network accessibility should be reviewed and restricted to trusted networks where appropriate.

Avahi should also be reviewed to determine whether multicast DNS discovery is required.

## 4. Windows Security Baseline

Inspected Windows Defender using PowerShell:

```powershell
Get-MpComputerStatus |
Select-Object AntivirusEnabled,RealTimeProtectionEnabled,BehaviorMonitorEnabled
```

Verified results:

| Defender Control | Status |
|---|---|
| Antivirus | True |
| Real-time protection | True |
| Behavior monitoring | True |

### Windows Firewall

Command:

```powershell
Get-NetFirewallProfile |
Select-Object Name,Enabled
```

Results:

| Firewall Profile | Enabled |
|---|---|
| Domain | True |
| Private | True |
| Public | True |

All three Windows Firewall profiles were enabled.

## 5. Active Directory Account Review

Inspected the training account `LabUser01` on Windows Server 2022.

Command:

```powershell
Get-ADUser LabUser01 -Properties Enabled,LockedOut,PasswordExpired |
Select-Object SamAccountName,Enabled,LockedOut,PasswordExpired
```

Results:

| Account Attribute | Result |
|---|---|
| SamAccountName | LabUser01 |
| Enabled | True |
| LockedOut | False |
| PasswordExpired | False |

### Group Membership

Command:

```powershell
Get-ADPrincipalGroupMembership LabUser01 |
Select-Object Name
```

Observed membership:

- Domain Users
- IT_Support

The group membership was consistent with the account's documented IT Support trainee role. Effective group permissions were not independently audited during this assessment.

## 6. Windows Security Log Investigation

Investigated Windows Security Event ID 4625, which records failed logon attempts.

Command:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 5 |
Select-Object TimeCreated,Id
```

Five recent events were returned, including:

- December 16, 2026 – 8:56:27 PM
- December 13, 2026 – 12:19:35 PM
- December 13, 2026 – 12:19:34 PM
- December 13, 2026 – 12:19:01 PM
- December 13, 2026 – 12:19:00 PM

Previously inspected details of the most recent event:

| Field | Observed Value |
|---|---|
| Account | LabUser01 |
| Source address | 127.0.0.1 |
| Logon type | 2 |
| Status | 0xC000006D |
| Substatus | 0xC000006A |
| Failure reason | Incorrect password |

**Analysis:** The event was consistent with a local interactive failed authentication attempt. The loopback address does not identify an external attacker. The available evidence did not establish brute-force activity or an external compromise.

## 7. Simulated Incident Response Assessment

### Scenario

A company SIEM generates alerts showing:

1. Twelve failed login attempts against an employee account.
2. A successful login following those failures.
3. An unfamiliar source IP address.
4. The employee confirms they did not attempt to log in.

### Junior SOC Analyst Response
- **Containment:** Prevent further unauthorized account access.
- **Investigation:** Correlate timestamps, source IP, account activity, devices and relevant logs.
- **Evidence preservation:** Preserve relevant logs and document actions.
- **Recovery:** Reset credentials, revoke active sessions or tokens where appropriate, and restore authorized access.
- **Monitoring:** Watch for recurring suspicious activity.
- **Escalation:** Report findings to the appropriate incident response team.

## 8. Key Skills Demonstrated

- Linux security baseline inspection.
- SELinux and firewalld verification.
- Windows Defender verification.
- Windows Firewall profile inspection.
- Active Directory user and group review.
- Network listening-port inspection.
- Windows Security Event Log analysis.
- Incident response and escalation.
- Security documentation and evidence-based reporting.

## 9. Final Assessment

The practical assessment demonstrated the ability to inspect security controls across Linux and Windows environments, review identity and access configurations, investigate authentication events, and apply basic incident response procedures.

All activities were inspection-based. No firewall rules, user accounts, passwords, packages, or system security configurations were modified during this assessment.

