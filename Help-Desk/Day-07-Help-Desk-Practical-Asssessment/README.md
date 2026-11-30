# Week 15 – Day 7: Help Desk Practical Assessment

## Ticket Information

- **Ticket ID:** HD-1507
- **Priority:** Normal
- **Category:** Windows Performance and Network Troubleshooting
- **Workstation:** WIN-11-PC1
- **Operating System:** Windows 11 Pro N, 26H2 (previously verified using winver)
- **Date:** November 30, 2026
- **Status:** Investigation completed; root cause not confirmed

## 1. Issue Description

A user reported that their workstation was running slowly and occasionally having difficulty accessing network resources.

The objective was to perform a basic Help Desk investigation covering Windows performance, network connectivity, DNS resolution, Windows events, proxy settings, and established network connections.

## 2. System Information

The following information was collected:

| Property | Result |
|---|---|
| Computer name | WIN-11-PC1 |
| PowerShell product name | Windows 10 Pro N for Workstations |
| Windows version reported | 2009 |
| OS build | 26300 |
| Total visible memory | 4,193,044 KB |
| Available memory | 1,506,248 KB |

PowerShell reported a Windows 10 product name, while the previously checked winver window identified the operating system as Windows 11 Pro N, version 26H2. This discrepancy was documented rather than assumed to be resolved.

## 3. Performance Investigation

### Memory

Used:

```powershell
Get-CimInstance Win32_OperatingSystem |
Select-Object TotalVisibleMemorySize, FreePhysicalMemory
```

Results:
- Total visible memory: 4,193,044 KB
- Free physical memory: 1,506,248 KB
- Approximately 1.44 GB available.

Memory usage was approximately 64.1%.

### CPU and Disk

Used:

```powershell
Get-Counter '\Processor(_Total)\% Processor Time',
'\PhysicalDisk(_Total)\% Disk Time' -SampleInterval 2 -MaxSamples 3
```

Results:

| Sample | CPU | Disk |
|---|---:|---:|
| 1 | 1.26% | 0.31% |
| 2 | 3.22% | 0.28% |
| 3 | 4.56% | 0.27% |

CPU and disk activity were low during testing.

## 4. Network Connectivity Investigation

### Default Gateway

```powershell
ping 192.168.114.2
```

Result: 4 packets received, 0% packet loss.

### External IP

```powershell
ping 8.8.8.8
```

Result:
- 4 packets received.
- 0% packet loss.
- Average response time: 24 ms.

Basic local and external IP connectivity was working during testing.

## 5. DNS Investigation

Commands used:

```powershell
nslookup microsoft.com
Resolve-DnsName microsoft.com
```

Observed results:

- nslookup returned `microsoft.com.localdomain`.
- Resolve-DnsName returned `microsoft.com`.
- Both returned IPv4 address `150.171.109.74`.
- Resolve-DnsName also returned an IPv6 address.

The workstation's DNS configuration included the connection-specific suffix `localdomain`.

The difference in DNS responses was documented for further investigation.

## 6. Windows Event Investigation

Used:

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'System'
    StartTime = (Get-Date).AddDays(-1)
}
```

A DNS Client Event ID 1014 warning was identified.

The message stated:

```text
Name resolution for the name wpad timed out
after none of the configured DNS servers responded.
```

The warning occurred on November 30, 2026, at 8:10:44 AM. Similar warnings were also found on November 26.

WPAD is associated with Web Proxy Auto-Discovery. The reason for the timeout was not established.

## 7. Proxy Configuration

Commands used:

```powershell
netsh winhttp show proxy
```

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' |
Select-Object AutoDetect, AutoConfigURL, ProxyEnable, ProxyServer
```

Results:
- WinHTTP: Direct access.
- ProxyEnable: 0.
- AutoConfigURL: Blank.
- ProxyServer: Blank.
- AutoDetect: No enabled value was displayed.

No manually configured proxy was identified.

## 8. Established Network Connections

Used:

```powershell
Get-NetTCPConnection -State Established |
Select-Object LocalAddress, LocalPort, RemoteAddress, RemotePort, State -First 15
```

Several established TCP connections were observed, including:
- Multiple connections using remote port 443.
- A connection from `192.168.114.11` to `192.168.114.25` on port 1514.

The port 1514 connection is consistent with the Wazuh agent's configured manager communication port. The output alone does not establish the identity of the remote service.

## 9. Final Assessment

The workstation successfully reached its default gateway and an external IP address.

CPU and disk utilization were low during the investigation. Available memory was approximately 1.44 GB out of 4 GB.

DNS resolution showed different hostname results between nslookup and Resolve-DnsName. Windows also recorded WPAD-related DNS timeout warnings.

The original intermittent performance and network access complaints were not fully reproduced. The investigation narrowed down areas for further review, but did not establish a single root cause.

No unnecessary network, proxy, service, or system configuration changes were made.

## 10. Skills Demonstrated

- Windows workstation troubleshooting
- Memory, CPU, and disk monitoring
- IP connectivity testing
- DNS troubleshooting
- Windows Event Viewer investigation
- Proxy configuration inspection
- TCP connection inspection
- Wazuh agent communication awareness
- Help Desk ticket documentation
- Evidence-based troubleshooting

**Lab Outcome:** Completed a practical Help Desk assessment using Windows diagnostic tools and documented confirmed findings, unresolved issues, and recommended follow-up investigation.
