# Week 16 – Day 2: IPv4 Subnetting and Address Planning

## Lab Information
- Lab ID: NET-1602
- Focus: IPv4 subnetting, CIDR notation, network addresses, and host ranges
- Environment: Networking fundamentals lab

## Objective
Practice identifying IPv4 subnets, calculating usable host addresses, and determining whether two devices belong to the same network.

## 1. Reviewed the Existing /24 Network

Used the workstation's previously verified network configuration.

| Setting | Value |
|---|---|
| IP Address | 192.168.114.11 |
| Subnet Mask | 255.255.255.0 |
| CIDR | /24 |
| Network Address | 192.168.114.0 |
| First Usable Address | 192.168.114.1 |
| Last Usable Address | 192.168.114.254 |
| Broadcast Address | 192.168.114.255 |
| Usable Hosts | 254 |

## 2. Identified Devices on the Same Subnet

Compared two workstation addresses:

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC-A | 192.168.114.11 | 255.255.255.0 |
| PC-B | 192.168.114.25 | 255.255.255.0 |

Result: Both devices belong to the same 192.168.114.0/24 subnet.

## 3. Calculated a /26 Subnet

Practiced subnet calculations using:

- IP Address: 192.168.10.25
- Subnet Mask: 255.255.255.192
- CIDR: /26

A /26 subnet contains 64 total addresses and 62 usable host addresses.

| Subnet Detail | Value |
|---|---|
| Network Address | 192.168.10.0 |
| First Usable Address | 192.168.10.1 |
| Last Usable Address | 192.168.10.62 |
| Broadcast Address | 192.168.10.63 |
| Usable Hosts | 62 |

## 4. Practiced Subnet Ranges

A /26 subnet divides the final octet into blocks of 64.

| Subnet | Address Range | Broadcast Address |
|---|---|---|
| 1 | 192.168.10.0–63 | 192.168.10.63 |
| 2 | 192.168.10.64–127 | 192.168.10.127 |
| 3 | 192.168.10.128–191 | 192.168.10.191 |
| 4 | 192.168.10.192–255 | 192.168.10.255 |

## 5. Compared Devices on Different Subnets

Compared two workstations using a /26 subnet mask.

| Device | IP Address | Network |
|---|---|---|
| PC-A | 192.168.10.25 | 192.168.10.0/26 |
| PC-B | 192.168.10.75 | 192.168.10.64/26 |

Result: The devices belong to different subnets.

Communication between these networks requires appropriate routing through a router or Layer 3 switch.

## 6. Final Subnet Calculation

Practiced identifying the network address for:

- IP Address: 192.168.20.130
- Subnet Mask: 255.255.255.192
- CIDR: /26

Correct results:

| Subnet Detail | Value |
|---|---|
| Network Address | 192.168.20.128 |
| First Usable Address | 192.168.20.129 |
| Last Usable Address | 192.168.20.190 |
| Broadcast Address | 192.168.20.191 |
| Usable Hosts | 62 |

## Skills Practiced

- Understanding IPv4 addresses and subnet masks
- Converting subnet masks to CIDR notation
- Identifying network and broadcast addresses
- Calculating usable host ranges
- Determining whether devices share a subnet
- Understanding when routing is required
- Applying subnetting to basic Help Desk troubleshooting

## Conclusion

This lab provided practical experience with IPv4 subnetting and address planning.

I practiced identifying network ranges, calculating usable host addresses, and comparing devices to determine whether they belong to the same subnet.

I also learned how subnet boundaries affect communication and why routing is necessary when devices belong to different networks.

These skills are useful when troubleshooting workstation connectivity and supporting small business networks.
