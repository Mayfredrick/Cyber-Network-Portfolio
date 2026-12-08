# Week 17 – Day 1: Windows Workstation Administration and System Assessment

Lab ID: WIN-1701  
Category: Windows Administration / IT Support  
Environment: VMware Workstation – Windows Virtual Machine  
Status: Completed

## 1. Lab Objectives

The objective of this lab was to perform a practical Windows workstation assessment using PowerShell and built-in Windows administration utilities.

The assessment covered:

- Windows operating system identification
- Local user accounts and group membership
- Windows services
- Network configuration
- System uptime and hardware resources
- Disk and memory utilization
- Windows activation and licensing
- Windows Firewall and Microsoft Defender
- Windows Event Viewer troubleshooting
- DNS and time synchronization
- Windows system integrity
- Installed Windows updates

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation |
| Computer name | WIN-11-PC1 |
| Windows edition | Pro N for Workstations |
| DISM edition identifier | ProfessionalWorkstationN |
| Windows version displayed by winver | 26H2 |
| OS build | 26300.10075 |
| Architecture | 64-bit |
| Processor | Intel Core i5-8265U @ 1.60 GHz |
| Visible RAM | 4 GB |
| System drive | C: – 63.03 GB |
| File system | NTFS |

OS identification note: 'Get-ComputerInfo' reported Windows 10 Pro N for Workstations, while 'winver' displayed Windows 11 Pro N. DISM confirmed the edition identifier 'ProfessionalWorkstationN'. The discrepancy between the OS product-name displays was documented rather than assumed resolved.

## 3. User Account and Permissions Assessment

--- Commands

'powershell
whoami
Get-LocalUser
whoami /groups
'

--- Findings

- Logged-in account: 'WIN-11-PC1\dogos'
- Local user accounts were enumerated.
- The current account belongs to the local Administrators group.
- The PowerShell session reported High Mandatory Level.

The account and group checks helped establish the user's local permissions and administrative context.

## 4. Windows Services Assessment

--- Command

'powershell
Get-Service | Where-Object {$_.Status -eq "Running"} | Select-Object -First 15 Name, DisplayName, Status
'

Fifteen running Windows services were inspected.

Examples included:

- Application Information
- Windows Audio
- Base Filtering Engine
- Cryptographic Services
- DCOM Server Process Launcher
- OpenVPN Agent

The assessment also identified the following service states:

| Service | Status | Startup type |
|---|---|---|
| BITS | Stopped | Manual |
| Cryptographic Services | Running | Automatic |
| Windows Update | Stopped | Manual |
| Windows Time | Running | — |

No service configuration changes were made.

## 5. Network Configuration Assessment

--- Command

'powershell
ipconfig /all
'

--- Ethernet0 Configuration

| Setting | Value |
|---|---|
| Network adapter | Intel(R) 82574L |
| IPv4 address | 192.168.114.11 |
| Subnet mask | 255.255.255.0 |
| Default gateway | 192.168.114.2 |
| DHCP enabled | Yes |
| DHCP server | 192.168.114.253 |
| DNS server | 192.168.114.2 |
| Connection DNS suffix | localdomain |

Additional observations:

- IP routing was disabled.
- Ethernet0 was the active network adapter.
- OpenVPN virtual adapters were disconnected at the time of inspection.

## 6. System Performance Assessment

--- System Uptime

Command:

'powershell
(Get-CimInstance Win32_OperatingSystem).LastBootUpTime
'

Reported last boot:

December 7, 2026, 7:39:16 AM.

--- Disk Capacity

Command:

'powershell
Get-Volume -DriveLetter C
'

| Measurement | Result |
|---|---:|
| Total capacity | 63.03 GB |
| Available space | 24.03 GB |
| Used space | 39.00 GB |
| Free space | Approximately 38.1% |

The volume reported Healthy and Operational Status OK.

--- Memory Assessment

Command:

'powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object @{Name="TotalRAM_GB";Expression={[math]::Round($_.TotalVisibleMemorySize/1MB,2)}},
@{Name="FreeRAM_GB";Expression={[math]::Round($_.FreePhysicalMemory/1MB,2)}}
'

| Measurement | Result |
|---|---:|
| Total visible RAM | 4.0 GB |
| Available RAM | 1.1 GB |
| Used RAM | 2.9 GB |
| Memory utilization | Approximately 72.5% |

--- Top Memory-Consuming Processes

Command:

'powershell
Get-Process |
Sort-Object WorkingSet64 -Descending |
Select-Object -First 10 ProcessName,
@{Name="Memory_MB";Expression={[math]::Round($_.WorkingSet64/1MB,2)}}
'

| Process | Memory |
|---|---:|
| Memory Compression | 348.18 MB |
| explorer | 192.93 MB |
| jetbrains-toolbox | 184.03 MB |
| MsMpEng | 146.18 MB |
| msedge | 125.02 MB |
| PhoneExperienceHost | 106.79 MB |
| OpenVPNConnect | 85.43 MB |
| powershell | 74.92 MB |
| msedgewebview2 | 73.22 MB |
| dwm | 73.12 MB |

--- CPU Assessment

Command:

'powershell
Get-CimInstance Win32_Processor |
Select-Object Name, NumberOfCores, NumberOfLogicalProcessors, LoadPercentage
'

Findings:

- Processor: Intel Core i5-8265U @ 1.60 GHz.
- Two processor entries were returned.
- Each entry reported one core.
- Reported CPU loads were 3% and 5%.
- Logical processor information was blank.

The total VM CPU allocation was not independently established from this output.

## 7. Windows Activation and Licensing

--- Commands

'powershell
slmgr /xpr
slmgr /dlv
'

--- Findings

| Property | Result |
|---|---|
| License channel | VOLUME_KMSCLIENT |
| License status | Notification |
| Notification reason | 0xC004F056 |

Windows reported Notification mode.

The workstation is configured as a KMS volume-licensing client. The underlying activation issue was not established.

No licensing configuration changes were made.

## 8. Windows Firewall Assessment

Command:

'powershell
Get-NetFirewallProfile |
Select-Object Name, Enabled, DefaultInboundAction, DefaultOutboundAction
'

| Profile | Enabled |
|---|---|
| Domain | True |
| Private | True |
| Public | True |

All three firewall profiles reported enabled.

The inbound and outbound default actions displayed NotConfigured. Effective firewall policy was not independently established.

## 9. Microsoft Defender Assessment

Command:

'powershell
Get-MpComputerStatus |
Select-Object AntivirusEnabled, RealTimeProtectionEnabled,
AntispywareEnabled, AntivirusSignatureLastUpdated
'

--- Findings

| Security setting | Result |
|---|---|
| Antivirus enabled | True |
| Real-time protection | True |
| Antispyware enabled | True |
| Last signature update | December 7, 2026, 5:20:45 PM |

The three reported protection settings were enabled.

## 10. Windows Event Log Troubleshooting

Command:

'powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    Level = 2,3
    StartTime = (Get-Date).AddDays(-1)
} -MaxEvents 10 |
Select-Object TimeCreated, Id, LevelDisplayName, ProviderName, Message
'

The following events were identified:

| Event ID | Provider | Observation |
|---|---|---|
| 27 | Intel Network Adapter | Network link disconnected |
| 134 | Windows Time Service | DNS resolution failure for time.windows.com |
| 10016 | DistributedCOM | COM permission warnings |
| 7023 | Service Control Manager | Downloaded Maps Manager terminated |
| 1014 | DNS Client | WPAD name resolution timeout |
| 2042 | Windows Firewall | Configuration read failed – Access denied |

--- Troubleshooting observations

- Network link interruptions were recorded.
- DNS resolution for the Windows time server initially failed.
- WPAD name resolution timed out.
- Firewall configuration read errors were recorded.
- DistributedCOM permission warnings appeared.
- Downloaded Maps Manager recorded a service termination error.

These events were documented for further investigation. No unsupported root-cause conclusions were made.

## 11. DNS Troubleshooting and Verification

Command:

'powershell
Resolve-DnsName time.windows.com
'

--- Results

The hostname successfully resolved through a CNAME:

'time.windows.com' → 'twc.trafficmanager.net'

Returned IPv4 address:

'168.61.215.74'

This demonstrated that the earlier DNS resolution failure was not reproducible during the subsequent test.

## 12. Windows Time Synchronization

Commands:

'powershell
Get-Service W32Time
w32tm /query /status
'

--- Findings

- Windows Time service status: Running.
- Leap Indicator: 0 (no warning).
- Stratum: 5.
- Reference IP: 168.61.215.74.
- Last successful synchronization: December 8, 2026, 1:36:38 AM.
- Source: time.windows.com,0x9.
- Poll interval: 1,024 seconds.

The workstation reported successful time synchronization.

## 13. Windows System Integrity Checks

--- System File Checker

Command:

'powershell
sfc /verifyonly
'

Result:

'Windows Resource Protection did not find any integrity violations.'

--- DISM Component Store Health

Command:

'powershell
DISM /Online /Cleanup-Image /CheckHealth
'

Result:

'No component store corruption detected.'

Both checks completed successfully.

No repair operations were performed.

## 14. Installed Windows Updates

Command:

'powershell
Get-HotFix |
Sort-Object InstalledOn -Descending |
Select-Object -First 10 HotFixID, Description, InstalledOn
'

Updates returned:

| Hotfix | Installation date |
|---|---|
| KB5137006 | November 30, 2026 |
| KB5132057 | November 26, 2026 |
| KB5132056 | November 26, 2026 |
| KB5121794 | October 16, 2026 |
| KB5128942 | October 13, 2026 |
| KB5054156 | October 13, 2026 |

These are the six entries returned by the command. The output does not establish whether every available Windows update is installed.

## 15. Key Findings and Outstanding Issues

--- Positive findings

- Disk volume reported Healthy.
- Windows Defender protections reported enabled.
- All three Windows Firewall profiles reported enabled.
- DNS resolution succeeded during follow-up testing.
- Windows Time reported successful synchronization.
- SFC found no protected system file integrity violations.
- DISM detected no component-store corruption.

--- Items requiring further investigation

1. Windows activation remains in Notification mode.
2. Network adapter disconnection warnings were recorded.
3. DNS and WPAD resolution failures appeared in the event logs.
4. Windows Firewall configuration read errors were recorded.
5. DistributedCOM and Downloaded Maps Manager events require further context.
6. Windows edition/product-name reporting differed between system tools.

No configuration changes or repairs were made during this assessment.

## 16. Skills Demonstrated

- Windows workstation administration
- PowerShell system administration
- Local account and group inspection
- Windows service management and assessment
- IPv4 network troubleshooting
- DHCP and DNS configuration inspection
- Disk and memory utilization analysis
- CPU and process monitoring
- Windows activation and licensing assessment
- Firewall and antivirus verification
- Windows Event Log investigation
- NTP time synchronization troubleshooting
- SFC and DISM integrity checks
- Windows update inventory

## 17. Lab Conclusion

Completed a practical Windows workstation administration and system assessment using PowerShell and native Windows troubleshooting utilities.

The exercise provided hands-on experience identifying workstation configuration details, evaluating resource utilization, inspecting security controls, investigating event logs, verifying DNS and time synchronization, and checking Windows system integrity.

The findings were documented based on actual command output. Unresolved issues were retained for further investigation rather than making unverified configuration changes.


