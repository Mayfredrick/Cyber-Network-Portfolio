# Week 17 – Day 3: Active Directory Fundamentals

**Lab ID:** WIN-1703  
**Focus:** Windows Server, Active Directory Domain Services, Organizational Units, User Accounts, Computer Accounts, Security Groups, and Group Membership Auditing.

## 1. Lab Overview

This lab explored an existing Active Directory environment using Windows Server 2022 Datacenter.

The objective was to understand how Active Directory organizes network resources, manages user and computer accounts, and uses security groups to assign administrative access.

The existing domain was inspected without creating duplicate organizational units or modifying existing accounts and group memberships.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Server hostname | WINSERV22 |
| Operating system | Windows Server 2022 Datacenter |
| Architecture | 64-bit |
| Domain | homelab.local |
| NetBIOS name | HOMELAB |
| Domain controller IP | 192.168.114.12 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.114.2 |
| DNS server | 192.168.114.12 |
| Forest | homelab.local |
| Domain functional level | Windows Server 2016 |

**Important:** The Windows Server operating system is Windows Server 2022. The Windows2016Domain value represents the Active Directory domain functional level, not the installed operating system version.

## 3. Active Directory Domain Controller Verification

Commands used:

```powershell
Get-ComputerInfo |
Select-Object WindowsProductName, WindowsVersion, OsBuildNumber, CsName, OsArchitecture
```

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain, Workgroup
```

```powershell
Get-Service NTDS,DNS,Netlogon |
Select-Object Name, Status, StartType
```

```powershell
Get-ADDomainController -Identity $env:COMPUTERNAME |
Select-Object HostName, Domain, Forest, IPv4Address, IsGlobalCatalog
```

### Verified results

- Server identified as WINSERV22.
- Domain membership confirmed: homelab.local.
- PartOfDomain: True.
- NTDS service: Running.
- DNS service: Running.
- Netlogon service: Running.
- Server confirmed as a Global Catalog.

## 4. Active Directory Domain Information

Command:

```powershell
Get-ADDomain |
Select-Object DNSRoot, NetBIOSName, DomainMode, PDCEmulator
```

Verified configuration:

- DNS Root: homelab.local
- NetBIOS Name: HOMELAB
- Domain Mode: Windows2016Domain
- PDC Emulator: WinServ22.homelab.local

## 5. Organizational Unit (OU) Structure

Command:

```powershell
Get-ADOrganizationalUnit -Filter * |
Select-Object Name, DistinguishedName
```

Nine existing organizational units were identified:

| Organizational Unit | Distinguished Name |
|---|---|
| Domain Controllers | OU=Domain Controllers,DC=homelab,DC=local |
| IT | OU=IT,DC=homelab,DC=local |
| Workstations | OU=Workstations,DC=homelab,DC=local |
| HR | OU=HR,DC=homelab,DC=local |
| Finance | OU=Finance,DC=homelab,DC=local |
| Sales | OU=Sales,DC=homelab,DC=local |
| Servers | OU=Servers,DC=homelab,DC=local |
| Service Accounts | OU=Service Accounts,DC=homelab,DC=local |
| Active Users | OU=Active Users,DC=homelab,DC=local |

**Observation:** The domain already had a departmental OU structure. No duplicate OUs were created.

## 6. Active Directory User Account Inspection

Command:

```powershell
Get-ADUser -Filter * -Properties Department |
Select-Object Name, SamAccountName, Enabled, Department, DistinguishedName
```

The account inventory returned 13 user accounts.

Observations included:

- Both enabled and disabled accounts.
- Accounts organized in departmental OUs and the default Users container.
- Three Alice Smith entries, including two disabled entries and one enabled account.
- Department attributes were blank in the returned inventory.

**Administrative lesson:** Similar-looking account names should be investigated before making account changes. An OU location does not automatically populate the Department attribute.

No user accounts were modified or deleted.

## 7. Active Directory Computer Account Inspection

Command:

```powershell
Get-ADComputer -Filter * -Properties OperatingSystem |
Select-Object Name, OperatingSystem, Enabled, DistinguishedName
```

Six enabled computer accounts were identified.

| Computer | Operating System | Location |
|---|---|---|
| WINSERV22 | Windows Server 2022 Datacenter | Domain Controllers |
| PC1-WIN10 | Windows 10 Enterprise | Workstations |
| WIN10 | Not populated | Computers |
| ITPC01 | Not populated | Computers |
| ITPC02 | Not populated | Computers |
| ADIT10 | Not populated | Computers |

**Observation:** Four computer accounts did not have an OperatingSystem value populated in the returned results.

The inventory confirms that the accounts were enabled; it does not establish whether the corresponding computers were online.

## 8. Security Group Inspection

Command:

```powershell
Get-ADGroup -Filter * |
Select-Object Name, GroupScope, GroupCategory, DistinguishedName
```

The inventory returned 55 security groups, including built-in Windows groups, standard domain groups, and custom departmental groups.

### Custom departmental groups

| Group | Group Scope | Department |
|---|---|---|
| IT_Admins | Global | IT |
| IT_Support | Global | IT |
| HR_Users | Global | HR |
| Finance_Users | Global | Finance |
| Sales_Users | Global | Sales |
| Sales1 | Global | Sales |

All six custom groups were identified as Global security groups.

## 9. Security Group Membership Verification

The following commands were used to inspect direct group membership.

```powershell
Get-ADGroupMember -Identity "CN=IT_Admins,OU=IT,DC=homelab,DC=local"
```

```powershell
Get-ADGroupMember -Identity "CN=IT_Support,OU=IT,DC=homelab,DC=local"
```

```powershell
Get-ADGroupMember -Identity "CN=HR_Users,OU=HR,DC=homelab,DC=local"
```

```powershell
Get-ADGroupMember -Identity "CN=Finance_Users,OU=Finance,DC=homelab,DC=local"
```

```powershell
Get-ADGroupMember -Identity "CN=Sales_Users,OU=Sales,DC=homelab,DC=local"
```

```powershell
Get-ADGroupMember -Identity "CN=Sales1,OU=Sales,DC=homelab,DC=local"
```

### Verified direct memberships

| Security Group | Direct Members |
|---|---|
| IT_Admins | John Admin |
| IT_Support | Alice Smith, Bob Johnson, Carol Davis |
| HR_Users | Sarah Brown |
| Finance_Users | David Miller |
| Sales_Users | Lisa Wilson |
| Sales1 | John Admin |

## 10. Domain Admins Membership Audit

Command:

```powershell
Get-ADGroupMember -Identity "CN=Domain Admins,CN=Users,DC=homelab,DC=local"
```

The direct membership results showed:

- Administrator — User
- Sales1 — Group

A second command was used to inspect nested membership:

```powershell
Get-ADGroupMember -Identity "CN=Domain Admins,CN=Users,DC=homelab,DC=local" -Recursive |
Select-Object Name, SamAccountName, ObjectClass
```

### Recursive membership results

| Account | Object Class |
|---|---|
| Administrator | User |
| John Admin | User |

### Security finding: Nested administrative privileges

John Admin is a member of the Sales1 group.

Sales1 is directly nested inside Domain Admins.

The recursive membership query confirmed that John Admin is an effective member of Domain Admins through this nested group relationship.

**Security concern:** A departmental Sales group nested inside Domain Admins creates an unnecessary potential administrative privilege exposure unless there is a documented business requirement.

**Recommended administrative practice:** Review nested group membership and apply least privilege. Departmental groups should not receive domain-wide administrative privileges without an approved requirement.

No group memberships were changed during this lab.

## 11. Troubleshooting Experience

During group membership inspection, the initial command using the short identity `IT_Admins` returned an object-not-found error.

The group was located successfully using its full Distinguished Name:

```powershell
Get-ADGroupMember -Identity "CN=IT_Admins,OU=IT,DC=homelab,DC=local"
```

This reinforced the importance of understanding Distinguished Names and Active Directory object locations.

## 12. Skills Demonstrated

- Active Directory domain inspection.
- Domain controller identification and verification.
- Domain and forest information discovery.
- Organizational Unit enumeration.
- User account inventory.
- Computer account inventory.
- Security group enumeration.
- Group scope and category identification.
- Direct group membership inspection.
- Nested security group membership auditing.
- Domain Admins membership verification.
- Identifying potential privilege escalation and least-privilege concerns.
- PowerShell-based Windows Server administration.

## 13. Lab Completion Summary

The existing `homelab.local` Active Directory environment was successfully inspected.

The lab verified the domain controller, domain configuration, OU hierarchy, user and computer accounts, security groups, and departmental group memberships.

A nested group membership security concern was identified: John Admin receives effective Domain Admin membership through Sales1.

No existing users, computers, organizational units, or group memberships were modified.



---

*Portfolio note: This lab demonstrates practical Active Directory discovery, PowerShell administration, account organization, and security-group auditing in a Windows Server environment.*
