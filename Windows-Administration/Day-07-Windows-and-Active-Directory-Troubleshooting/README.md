# Week 17 – Day 7: Windows and Active Directory Troubleshooting

## Lab Overview

This lab focused on troubleshooting Windows workstation and Active Directory issues in a Windows Server 2022 domain environment.

The objective was to assess domain connectivity, troubleshoot DNS resolution, verify Active Directory user and computer accounts, review Group Policy processing, and validate the workstation's secure channel.

## Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | WINSERV22 |
| Server OS | Windows Server 2022 Datacenter |
| Active Directory Domain | homelab.local |
| Domain Controller IP | 192.168.114.12 |
| Client Workstation | WIN-11-PC1 |
| Client IP | 192.168.114.11 |
| Default Gateway | 192.168.114.2 |
| Client DNS Server | 192.168.114.12 |
| Domain User | HOMELAB\LabUser01 |

## 1. Windows Client Domain Membership

Verified the workstation's domain membership using:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain, Workgroup
```

**Results:**
- Computer: WIN-11-PC1
- Domain: homelab.local
- PartOfDomain: True

The workstation was successfully joined to the Active Directory domain.

## 2. DNS Troubleshooting

### Forward DNS Resolution

Verified domain name resolution:

```powershell
Resolve-DnsName homelab.local
```

The domain resolved to:

`192.168.114.12`

Verified the domain controller's LDAP service record:

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.homelab.local
```

The SRV record identified:
- Domain Controller: WinServ22.homelab.local
- LDAP Port: 389

Verified domain controller discovery:

```cmd
nltest /dsgetdc:homelab.local
```

The workstation successfully discovered WinServ22.homelab.local.

Additional DNS checks confirmed:
- WinServ22.homelab.local resolved to 192.168.114.12.
- Microsoft.com resolved successfully.
- The domain controller's reverse DNS lookup returned WINSERV22.

### Reverse DNS Issue Identified

The workstation's forward DNS A record existed:

| Hostname | Record Type | IP Address |
|---|---|---|
| WIN-11-PC1 | A | 192.168.114.11 |

However, the reverse DNS lookup for 192.168.114.11 initially failed.

The DNS server did not have a reverse lookup zone for the 192.168.114.0/24 network.

### Reverse DNS Correction

First, inspected the DNS zones:

```powershell
Get-DnsServerZone |
Select-Object ZoneName, ZoneType
```

Created the missing reverse lookup zone:

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.114.0/24" -ReplicationScope "Domain"
```

Verified the new zone:

```powershell
Get-DnsServerZone -Name "114.168.192.in-addr.arpa"
```

The zone was confirmed as:
- Primary
- AD-integrated
- Reverse lookup zone

Because the client-side DNS registration command required elevation, the PTR record was created directly on the domain controller:

```powershell
Add-DnsServerResourceRecordPtr -ZoneName "114.168.192.in-addr.arpa" -Name "11" -PtrDomainName "WIN-11-PC1.homelab.local."
```

Verified reverse DNS resolution:

```powershell
Resolve-DnsName 192.168.114.11
```

**Successful result:**

`192.168.114.11` → `WIN-11-PC1.homelab.local`

The reverse DNS issue was successfully corrected and verified.

## 3. Domain Controller Connectivity

Tested connectivity to the domain controller:

```powershell
Test-Connection 192.168.114.12 -Count 4
```

The workstation successfully communicated with the domain controller.

Tested important TCP service ports:

```powershell
Test-NetConnection 192.168.114.12 -Port 389
Test-NetConnection 192.168.114.12 -Port 88
Test-NetConnection 192.168.114.12 -Port 445
```

| Port | Service | Result |
|---|---|---|
| 389 | LDAP | Successful |
| 88 | Kerberos over TCP | Successful |
| 445 | SMB | Successful |

All three tested TCP ports were reachable.

## 4. Active Directory User Account Troubleshooting

On WINSERV22, inspected the domain user account:

```powershell
Get-ADUser -Identity "LabUser01" -Properties Enabled,LockedOut,PasswordExpired,PasswordLastSet |
Select-Object Name,SamAccountName,Enabled,LockedOut,PasswordExpired,PasswordLastSet
```

**Verified account information:**
- Account: LabUser01
- Enabled: True
- LockedOut: False
- PasswordExpired: False
- PasswordLastSet: 12/10/2026 9:18:01 PM

Inspected group membership:

```powershell
Get-ADPrincipalGroupMembership -Identity "LabUser01" |
Select-Object Name,GroupScope,GroupCategory
```

Verified memberships:
- Domain Users
- IT_Support

Verified the account's organizational unit:

```powershell
Get-ADUser -Identity "LabUser01" |
Select-Object Name,DistinguishedName
```

The account was located in:

`OU=Active Users,DC=homelab,DC=local`

No account configuration problem was identified during these checks.

## 5. Active Directory Computer Account Troubleshooting

Inspected the workstation's Active Directory computer object:

```powershell
Get-ADComputer -Identity "WIN-11-PC1" -Properties DNSHostName,Enabled,LastLogonDate |
Select-Object Name,DNSHostName,Enabled,LastLogonDate,DistinguishedName
```

**Verified results:**
- Computer: WIN-11-PC1
- DNS Hostname: WIN-11-PC1.homelab.local
- Enabled: True
- Organizational Unit: Workstations
- LastLogonDate: 12/13/2026 8:36:34 AM

The computer object was enabled and correctly located in the Workstations OU.

The workstation's A record was also verified in the domain DNS zone.

## 6. Group Policy Troubleshooting

On WIN-11-PC1, signed in as HOMELAB\LabUser01, executed:

```cmd
gpresult /r
```

**Verified results:**
- User: HOMELAB\LabUser01
- Workstation: WIN-11-PC1
- Policy source: WinServ22.homelab.local
- Last Group Policy processing: 12/14/2026 at 3:48:22 AM
- Applied Group Policy Objects: N/A
- Local Group Policy: Not Applied (Empty)

The workstation successfully processed Group Policy information from the domain controller, but no applied GPOs were reported for this user session.

The previously created `WIN17 Day5-IT-Security-Policy` GPO remained unlinked. Its settings were therefore not applied through that GPO.

An earlier remote computer-level Group Policy report attempt encountered an RPC unavailable error. Its root cause remained undetermined.

## 7. Domain Secure Channel Verification

Tested the workstation's secure channel:

```powershell
Test-ComputerSecureChannel -Verbose
```

**Result:**

```text
True
The secure channel between the local computer and the domain homelab.local is in good condition.
```

The workstation's secure channel was healthy. No repair was necessary.

## 8. Troubleshooting Results

| Troubleshooting Area | Result |
|---|---|
| Domain membership | Verified |
| Client-to-DC connectivity | Successful |
| Forward DNS resolution | Successful |
| Reverse DNS resolution | Corrected and verified |
| LDAP TCP connectivity | Successful |
| Kerberos TCP connectivity | Successful |
| SMB TCP connectivity | Successful |
| AD user account | Enabled and not locked |
| User group membership | Verified |
| AD computer account | Enabled and correctly placed |
| Group Policy processing | Reached domain controller; no applied GPOs reported |
| Secure channel | Healthy |
| Remote computer-level GPO reporting | RPC issue unresolved |

## 9. Skills Practiced

- Windows workstation troubleshooting
- Active Directory domain troubleshooting
- DNS forward and reverse lookup verification
- Reverse lookup zone creation
- PTR record management
- Domain controller discovery
- LDAP, Kerberos TCP, and SMB connectivity testing
- Active Directory user account inspection
- Active Directory computer account inspection
- Group Policy Resultant Set of Policy review
- Domain secure channel verification
- PowerShell-based troubleshooting

## Conclusion

Week 17 Day 7 provided practical experience troubleshooting Windows workstations and Active Directory domain services.

The main issue identified during the lab was the missing reverse DNS lookup zone for the workstation subnet. The issue was corrected by creating an AD-integrated reverse lookup zone and registering the workstation's PTR record.

The final checks confirmed that the workstation was domain-joined, could communicate with the domain controller, had a healthy computer account and secure channel, and could resolve its forward and reverse DNS records.

The remote computer-level Group Policy reporting RPC issue remained unresolved and was documented for further investigation.

**Lab Status: Completed**
