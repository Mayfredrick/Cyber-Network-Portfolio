# Week 16 – Day 3: DNS Troubleshooting and Name Resolution

## Lab Overview
Lab ID: NET-1603  
System: Windows 11 VM (WIN-11-PC1)  
Virtualization: VMware Workstation  
Network: VMware VMnet8 NAT

The goal of this lab was to investigate DNS name resolution, verify DNS connectivity, and identify why "nslookup" displayed an unexpected DNS suffix.

## 1. DNS Configuration

Inspected the Windows DNS client configuration.

| Setting | Result |
|---|---|
| Network Adapter | Ethernet0 |
| IPv4 Address | 192.168.114.11 |
| DNS Server | 192.168.114.2 |
| Default Gateway | 192.168.114.2 |
| DHCP Server | 192.168.114.253 |
| Connection-Specific DNS Suffix | localdomain |
| DHCP Enabled | Yes |

## 2. DNS Resolution Testing

Tested DNS resolution using Windows command-line tools.

Command:
powershell
nslookup microsoft.com


Observed result:
text
Server:  UnKnown
Address: 192.168.114.2

Name: microsoft.com.localdomain
Address: 150.171.109.74


The DNS server responded, but "nslookup" displayed the name with the "localdomain" suffix.

Command:
powershell
Resolve-DnsName microsoft.com


Observed result:
- Returned "microsoft.com" without the suffix.
- Returned IPv4 address "150.171.109.74".
- Returned an IPv6 address and name server records.

Direct external DNS test:
powershell
nslookup microsoft.com 8.8.8.8


Google DNS returned "microsoft.com" without the suffix.

## 3. DNS Connectivity Testing

Command:
powershell
Test-NetConnection 192.168.114.2 -Port 53


Result:
text
RemoteAddress    : 192.168.114.2
RemotePort       : 53
TcpTestSucceeded : True


This confirmed TCP connectivity to port 53. It did not independently verify UDP connectivity.

## 4. DNS Suffix Investigation

Inspected the Windows network adapter and DHCP information.

Observed:
- Connection-specific DNS suffix: "localdomain"
- DNS suffix search order: empty
- DHCP server: "192.168.114.253"

Then inspected the VMware DHCP configuration file:

"C:\ProgramData\VMware\vmnetdhcp.conf"

The active VMnet8 subnet section contained:

text
subnet 192.168.114.0 netmask 255.255.255.0 {
range 192.168.114.1 192.168.114.253;
option broadcast-address 192.168.114.255;
option domain-name-servers 192.168.114.2;
option domain-name "localdomain";
option netbios-name-servers 192.168.114.2;
option routers 192.168.114.2;
default-lease-time 1800;
max-lease-time 7200;
}


The "option domain-name "localdomain";" setting identifies the source of the DNS suffix in the VMware DHCP configuration.

The Windows VM continued to report:
- DHCP server: "192.168.114.253"
- DNS suffix: "localdomain"

## 5. Skills Practiced

- Inspecting Windows DNS client settings
- Using "nslookup" and "Resolve-DnsName"
- Testing DNS server TCP connectivity
- Understanding DNS suffixes
- Inspecting DHCP configuration
- Investigating VMware VMnet8 networking
- Collecting evidence before making configuration changes

## 6. Final Observations

The investigation identified the VMware DHCP configuration as the source of the "localdomain" suffix.

The DNS server responded to queries, and TCP port 53 was reachable. However, "nslookup" continued to display "microsoft.com.localdomain", while "Resolve-DnsName" returned "microsoft.com".

The exact reason for the difference between the two tools was not fully established during this lab.

No network or DNS configuration changes were made.

## Conclusion

This lab provided hands-on practice troubleshooting DNS resolution in a Windows virtual machine. It also demonstrated how inspecting DHCP configuration can help identify the source of unexpected network settings.

The investigation was completed using command-line tools, Windows network configuration, and VMware DHCP configuration files.
