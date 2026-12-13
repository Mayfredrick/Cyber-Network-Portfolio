# Week 17 – Day 6: Windows Client Domain Joining

**Lab ID:** WIN-1706  
**Focus:** Windows Client Administration, Active Directory, DNS, Domain Authentication, Group Policy  
**Environment:** VMware Workstation  
**Status:** Completed – Core Objectives Verified

## 1. Lab Objective

The objective of this lab was to join a Windows 11 workstation to an existing Active Directory domain, configure the correct DNS settings, authenticate using a domain user account, manage the workstation's computer object, and verify domain connectivity.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Domain Controller | WINSERV22 |
| Server OS | Windows Server 2022 Datacenter |
| Active Directory Domain | homelab.local |
| Domain Controller IP | 192.168.114.12 |
| Client Computer | WIN-11-PC1 |
| Client OS | Windows 11 Pro N |
| Client IP | 192.168.114.11 |
| Default Gateway | 192.168.114.2 |
| DNS Server | 192.168.114.12 |
| Domain User | LabUser01 |
| Target OU | Workstations |

## 3. Identify the Windows Client

Used PowerShell to inspect the workstation's computer and domain membership information.

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain, Workgroup
```

Initial results:

- Computer: WIN-11-PC1
- Domain: WORKGROUP
- PartOfDomain: False

The workstation was initially configured as a workgroup computer.

## 4. Verify Network Connectivity

Inspected the client's network adapter and IPv4 configuration.

Verified:
- IPv4 address: 192.168.114.11
- Subnet mask: 255.255.255.0
- Default gateway: 192.168.114.2
- Initial DNS server: 192.168.114.2

Confirmed connectivity to the domain controller using:

```powershell
ping 192.168.114.12
```

The domain controller responded successfully.

## 5. Configure Active Directory DNS

Changed the workstation's DNS server to the domain controller.

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.114.12
```

Verified the DNS configuration:

```powershell
Get-DnsClientServerAddress -InterfaceAlias "Ethernet0" -AddressFamily IPv4
```

Result: 192.168.114.12

This configuration allows the workstation to query the Active Directory DNS server for domain and domain-controller records.

## 6. Verify DNS Resolution and Domain Controller Discovery

Tested domain name resolution:

```powershell
nslookup homelab.local
```

The domain resolved to 192.168.114.12.

Located the domain controller:

```powershell
nltest /dsgetdc:homelab.local
```

Verified:
- Domain Controller: WinServ22.homelab.local
- Address: 192.168.114.12
- Domain: homelab.local
- Forest: homelab.local
- DC discovery completed successfully.

## 7. Join the Windows Client to Active Directory

Used the authorized domain administrator credentials to join the workstation.

```powershell
$Cred = Get-Credential "Administrator@homelab.local"

Add-Computer -DomainName "homelab.local" -Credential $Cred -Verbose
```

The first attempts encountered authentication and existing network-session conflicts.

Troubleshooting included:
- Verifying the Administrator account was enabled and not locked.
- Testing authentication against the domain controller.
- Identifying multiple existing IPC$ connections.
- Removing the conflicting network connections.
- Retrying the domain join.

The domain join eventually succeeded and Windows requested a restart.

After restarting, successfully signed in using:

`HOMELAB\LabUser01`

No passwords are included in this documentation.

## 8. Verify Domain Membership

Ran the following command on WIN-11-PC1:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain, Workgroup
```

Verified results:

| Property | Result |
|---|---|
| Computer | WIN-11-PC1 |
| Domain | homelab.local |
| PartOfDomain | True |

The workstation successfully joined the Active Directory domain.

## 9. Verify the Computer Object in Active Directory

On WINSERV22, inspected the workstation's computer account:

```powershell
Get-ADComputer -Identity "WIN-11-PC1" -Properties DNSHostName,Enabled |
Select-Object Name,DNSHostName,Enabled,DistinguishedName
```

Verified:
- Name: WIN-11-PC1
- DNS hostname: WIN-11-PC1.homelab.local
- Enabled: True
- Initial location: CN=Computers

## 10. Move the Computer into the Workstations OU

Moved the computer object from the default Computers container into the existing Workstations OU.

```powershell
Move-ADObject `
-Identity "CN=WIN-11-PC1,CN=Computers,DC=homelab,DC=local" `
-TargetPath "OU=Workstations,DC=homelab,DC=local"
```

Verified the new distinguished name:

```powershell
Get-ADComputer -Identity "WIN-11-PC1" |
Select-Object Name, DistinguishedName
```

Final location:

`CN=WIN-11-PC1,OU=Workstations,DC=homelab,DC=local`

The move completed successfully.

## 11. Update Group Policy

On WIN-11-PC1, signed in as LabUser01, executed:

```powershell
gpupdate /force
```

Group Policy update completed successfully.

Collected user-level Resultant Set of Policy information:

```powershell
gpresult /r
```

Verified:
- User: HOMELAB\LabUser01
- Workstation: WIN-11-PC1
- Group Policy processing server: WinServ22.homelab.local
- User OU: Active Users
- Security group membership included Domain Users and IT_Support.

**Observation:** The user-level report listed N/A under Applied Group Policy Objects. The report confirmed policy processing from the domain controller but did not show an applied user GPO.

## 12. Remote Computer Group Policy Troubleshooting

Attempted to generate a remote computer-level Group Policy report from WINSERV22:

```powershell
Get-GPResultantSetOfPolicy `
-Computer "WIN-11-PC1" `
-ReportType Html `
-Path "C:\WIN17-Day6-Computer-GPO.html"
```

The operation returned:

`The RPC server is unavailable. (0x800706BA)`

Additional troubleshooting:

**DNS resolution**

```powershell
Resolve-DnsName WIN-11-PC1.homelab.local
```

Result: 192.168.114.11

DNS resolution succeeded.

**ICMP connectivity**

```powershell
Test-Connection WIN-11-PC1 -Count 4
```

Result: Timed out.

**RPC Endpoint Mapper**

```powershell
Test-NetConnection WIN-11-PC1 -Port 135
```

Result:

`TcpTestSucceeded: True`

TCP port 135 was reachable.

**RPC service**

```powershell
Get-Service RpcSs
```

Result: Running.

**Firewall inspection**

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Service Management" |
Select-Object DisplayName, Enabled, Profile, Direction, Action
```

The inspected Remote Service Management rules were disabled.

An attempt to enable the Domain-profile RPC Endpoint Mapper rule was blocked by:

`Access is denied. (System Error 5)`

The logged-in LabUser01 account did not have sufficient privileges to modify the firewall configuration.

**Troubleshooting conclusion:**

Remote computer-level Group Policy reporting remained unsuccessful. Disabled remote-management firewall rules were identified as a possible contributing factor, but the exact cause was not conclusively established. No firewall configuration changes were made.

## 13. Verify the Domain Secure Channel

Initially, a secure-channel verification attempt returned an error indicating that the domain could not be contacted.

A subsequent verification succeeded:

```powershell
Test-ComputerSecureChannel -Verbose
```

Final result:

`True`

The command confirmed:

`The secure channel between the local computer and the domain homelab.local is in good condition.`

This verifies that the workstation's domain secure channel was functioning when the successful test was performed.

## 14. Final Lab Results

| Objective | Result |
|---|---|
| Identify Windows client | Completed |
| Verify network connectivity | Successful |
| Configure AD DNS | Successful |
| Discover domain controller | Successful |
| Join Active Directory domain | Successful |
| Authenticate with domain user | Successful |
| Verify domain membership | Successful |
| Verify AD computer object | Successful |
| Move computer to Workstations OU | Successful |
| Run Group Policy update | Successful |
| Collect user-level GPResult | Completed |
| Verify secure channel | Successful |
| Generate remote computer GPO report | Unresolved RPC error |

## 15. Skills Demonstrated

- Windows workstation administration
- Active Directory domain joining
- DNS client configuration
- Domain controller discovery
- Domain authentication
- Active Directory computer account management
- Organizational Unit administration
- Group Policy updating and reporting
- RPC connectivity troubleshooting
- Windows Firewall inspection
- Domain secure-channel verification
- PowerShell troubleshooting

## 16. Key Learning Outcomes

This lab demonstrated that joining a Windows workstation to Active Directory requires more than entering a domain name.

Correct DNS configuration is essential for domain controller discovery and authentication.

A successful domain join should be followed by verification of domain membership, computer-account status, organizational unit placement, and secure-channel health.

The RPC troubleshooting exercise also demonstrated that DNS resolution and TCP port 135 connectivity do not guarantee that all remote Group Policy reporting requirements are satisfied.

**Overall Result:** The core Windows client domain-joining objectives were completed and verified. Remote computer-level Group Policy reporting remains an outstanding troubleshooting item.
