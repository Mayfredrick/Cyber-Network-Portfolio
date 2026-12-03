# Week 16 – Day 4: DHCP Troubleshooting and IP Address Assignment

## Lab Overview

Lab ID: NET-1604  
Environment: Windows 11 VM – WIN-11-PC1  
Virtualization: VMware Workstation – VMnet8  
Focus: DHCP configuration, IP address assignment, lease renewal, gateway connectivity, and DNS troubleshooting.

## Objectives

- Inspect the workstation's IPv4 configuration.
- Identify the DHCP server.
- Review DHCP lease information.
- Renew the DHCP lease.
- Verify network connectivity.
- Compare local DNS resolution with an external DNS server.

## Tools and Commands

- PowerShell
- ipconfig
- Get-CimInstance
- Get-NetIPAddress
- Get-DnsClient
- ping
- nslookup

## Lab Findings

### 1. DHCP Configuration

Inspected the Ethernet0 network adapter using ipconfig /all.

| Setting | Result |
|---|---|
| IPv4 Address | 192.168.114.11 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.114.2 |
| DHCP Server | 192.168.114.253 |
| DNS Server | 192.168.114.2 |
| DHCP Enabled | Yes |
| DNS Suffix | localdomain |

### 2. DHCP Lease Inspection

Used PowerShell to inspect DHCP lease information.

The adapter reported DHCP enabled.

The lease information returned by CIM showed an obtained time of 10:29:08 AM and an expiration time of 10:59:08 AM. The initial ipconfig /all output showed a different lease obtained time. These values were recorded as displayed rather than assumed to be identical.

### 3. DHCP Lease Renewal

Executed:

powershell
ipconfig /renew "Ethernet0"


The command completed without displaying an error.

After renewal, the assigned IPv4 address remained 192.168.114.11. The lease expiration time advanced from 10:59:07 AM to 11:22:44 AM in the subsequent check.

A later check showed an expiration time of 11:37:44 AM.

### 4. Gateway Connectivity

Executed:

powershell
ping 192.168.114.2


Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: Less than 1 ms

The workstation successfully reached its default gateway.

### 5. External Connectivity

Executed:

powershell
ping 8.8.8.8


Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 23 ms

External IP connectivity was successful during testing.

### 6. DNS Resolution Comparison

Tested the local DNS server:

powershell
nslookup microsoft.com


The response displayed:

text
Server:  UnKnown
Address:  192.168.114.2

Name:    microsoft.com.localdomain
Address: 150.171.109.74


Then tested Google DNS:

powershell
nslookup microsoft.com 8.8.8.8


The response displayed the canonical name microsoft.com, with IPv4 address 150.171.109.74 and IPv6 address 2603:1061:14:47::1.

Both tests returned the same IPv4 address, but the displayed DNS names differed.

### 7. DNS Suffix Verification

Executed:

powershell
Get-DnsClient -InterfaceAlias "Ethernet0" |
Select-Object InterfaceAlias,ConnectionSpecificSuffix,UseSuffixWhenRegistering


Observed:
- Interface: Ethernet0
- Connection-specific suffix: localdomain
- Use suffix when registering: False

This matches the VMware DHCP configuration previously inspected, which included:

text
option domain-name "localdomain";


The exact reason for the difference in displayed DNS names was not established.

## Skills Demonstrated

- Windows IP configuration inspection
- DHCP server identification
- DHCP lease inspection and renewal
- IPv4 addressing
- Default gateway testing
- External network connectivity testing
- DNS troubleshooting
- Comparing local and external DNS responses
- PowerShell network administration

## Conclusion

This lab provided hands-on practice with DHCP troubleshooting and Windows network configuration.

The workstation retained its DHCP-assigned IPv4 address after renewal. Gateway and external connectivity tests were successful, with no packet loss.

The DNS comparison showed a difference between the local DNS response and Google DNS response. The connection-specific DNS suffix was verified as localdomain, consistent with the VMware DHCP configuration.

No network configuration changes were made during this lab.
