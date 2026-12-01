# Week 16 – Day 1: TCP/IP and IPv4 Configuration

## Lab Information
- **Lab ID:** NET-1601
- **Computer:** WIN-11-PC1
- **Environment:** VMware Workstation – VMnet8
- **Focus:** IPv4 configuration, routing, DHCP, DNS, and network connectivity

## Objective
Inspect a Windows workstation's network configuration and understand how it communicates with devices on the local network and external networks.

## 1. IPv4 Network Configuration

Used `ipconfig /all` to inspect the workstation's network settings.

| Setting | Result |
|---|---|
| Computer Name | WIN-11-PC1 |
| Network Adapter | Ethernet0 |
| IPv4 Address | 192.168.114.11 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.114.2 |
| DHCP Enabled | Yes |
| DHCP Server | 192.168.114.253 |
| DNS Server | 192.168.114.2 |
| DNS Suffix | localdomain |

The workstation received its IPv4 configuration through DHCP.

## 2. Routing Table Inspection

Used `route print -4` to review the workstation's IPv4 routes.

Findings:
- The local network route was `192.168.114.0/24`.
- The default route pointed to `192.168.114.2`.
- No persistent routes were configured.

This confirmed that Windows had a route for local network traffic and a default route for destinations outside the local subnet.

## 3. Network Connectivity Testing

Used PowerShell and the `ping` command to test connectivity.

| Test | Result |
|---|---|
| Gateway – 192.168.114.2 | 4 replies, 0% packet loss |
| External IP – 8.8.8.8 | 4 replies, 0% packet loss |
| External average response time | 26 ms |

Both tests were successful during the lab.

## 4. DNS Testing

Used `Resolve-DnsName microsoft.com` to test name resolution.

Results:
- IPv4 address returned: `150.171.109.72`
- IPv6 address returned: `2603:1061:14:71::1`
- DNS authority records were also returned.

Inspected DNS settings with `Get-DnsClient` and `Get-DnsClientServerAddress`.

Findings:
- Configured IPv4 DNS server: `192.168.114.2`
- Connection-specific DNS suffix: `localdomain`

The DNS suffix was present on Ethernet0. Its origin was not established during this lab.

## 5. Knowledge Check

**Question:** A workstation needs to communicate with an external IP address. Which device does it send traffic to first?

**Answer:** A – The default gateway.

The workstation uses its routing table to determine that the external destination is outside its local subnet. It forwards the traffic to its default gateway, `192.168.114.2`.

## Skills Practiced

- Inspecting Windows IPv4 network settings
- Understanding IP addresses and subnet masks
- Identifying default gateways and DHCP servers
- Reviewing IPv4 routing tables
- Testing local and external connectivity
- Checking DNS configuration and name resolution
- Using PowerShell for network troubleshooting

## Conclusion

I inspected a Windows workstation's IPv4 configuration, reviewed its routing table, and tested local and external connectivity.

The workstation successfully reached its default gateway and an external IP address with no packet loss during testing. DNS name resolution also succeeded.

I identified a `localdomain` connection-specific DNS suffix and documented it without making network configuration changes.

These exercises helped me practice basic networking checks used in Help Desk and entry-level network support roles.
