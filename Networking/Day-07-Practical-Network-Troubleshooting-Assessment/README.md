# Week 16 – Day 7: Practical Network Troubleshooting Assessment

Lab ID: NET-1607  
Focus: Network Troubleshooting, Default Gateways, Static Routes, VLAN Configuration  
Environment: Cisco Packet Tracer  
Status: Completed

## 1. Lab Overview

The objective of this lab was to apply practical network troubleshooting skills using the network topology developed during Week 16 Days 5 and 6.

Three controlled network faults were introduced, diagnosed, corrected, and verified through connectivity testing.

The exercises focused on:
- Default gateway troubleshooting
- Static route troubleshooting
- VLAN assignment troubleshooting
- Router and switch configuration verification
- Network connectivity testing

## 2. Network Topology

The lab reused the existing two-router, two-switch topology.

- Network devices

- Routers: R1 and R2
- Switches: SW1 and SW2
- End devices: PC-A, PC-B, PC-C, PC-D, PC-E

- IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC-A | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC-B | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC-C | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC-D | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |
| PC-E | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| R1 G0/0 | 10.0.0.1 | 255.255.255.252 | N/A |
| R2 G0/0 | 10.0.0.2 | 255.255.255.252 | N/A |
| R1 G0/1.10 | 192.168.10.1 | 255.255.255.0 | N/A |
| R1 G0/1.20 | 192.168.20.1 | 255.255.255.0 | N/A |
| R2 G0/1 | 192.168.30.1 | 255.255.255.0 | N/A |

## 3. Exercise 1 – Missing Default Gateway

- Fault introduced

PC-A's default gateway was temporarily removed.

- Troubleshooting

Attempted to reach PC-E:

ping 192.168.30.10

Result:
- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

- Diagnosis

PC-A could not forward traffic to remote networks because its default gateway was missing.

- Corrective action

Restored PC-A's default gateway:

192.168.10.1

- Verification

Repeated the ping to PC-E.

Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- TTL: 126

Outcome: Connectivity successfully restored.

## 4. Exercise 2 – Missing Static Route on R2

- Fault introduced

Removed the static route to the VLAN 10 network from R2.

Command used:

no ip route 192.168.10.0 255.255.255.0 10.0.0.1

- Troubleshooting

Inspected the routing table:

show ip route

The route to 192.168.10.0/24 was missing.

PC-C attempted to reach PC-E:

ping 192.168.30.10

Result:
- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

- Diagnosis

R2 was missing the return route to the VLAN 10 network.

- Corrective action

Restored the static route on R2:

ip route 192.168.10.0 255.255.255.0 10.0.0.1

- Verification

Ran:

show ip route

Confirmed the route was present:

S 192.168.10.0/24 [1/0] via 10.0.0.1

Retested connectivity from PC-C to PC-E.

Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Minimum latency: 0 ms
- Maximum latency: 11 ms
- Average latency: 7 ms
- TTL: 126

Outcome: Connectivity successfully restored.

## 5. Exercise 3 – Incorrect VLAN Assignment

- Fault introduced

PC-E's switch port, SW2 Fa0/3, was temporarily assigned to VLAN 20 instead of VLAN 30.

Command used:

switchport access vlan 20

- Troubleshooting

Inspected the switch VLAN configuration:

show vlan brief

Observed:

| VLAN | Name | Ports |
|---|---|---|
| 10 | IT_SUPPORT | Fa0/1 |
| 20 | CYBERSECURITY | Fa0/2, Fa0/3 |
| 30 | REMOTE_LAN | Gi0/1 |

PC-E's port was incorrectly assigned to VLAN 20.

- Connectivity test

From PC-C:

ping 192.168.30.10

Result:
- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

- Corrective action

Restored the correct VLAN assignment for SW2 Fa0/3:

switchport access vlan 30

- Verification

Ran:

show vlan brief

Confirmed:

| VLAN | Name | Ports |
|---|---|---|
| 10 | IT_SUPPORT | Fa0/1 |
| 20 | CYBERSECURITY | Fa0/2 |
| 30 | REMOTE_LAN | Fa0/3, Gi0/1 |

Retested connectivity from PC-C to PC-E.

Result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Minimum latency: 0 ms
- Maximum latency: 27 ms
- Average latency: 6 ms
- TTL: 126

Outcome: Connectivity successfully restored.

## 6. Troubleshooting Results Summary

| Exercise | Fault | Corrective Action | Final Result |
|---|---|---|---|
| 1 | Missing default gateway | Restored gateway on PC-A | Successful |
| 2 | Missing static route | Restored route on R2 | Successful |
| 3 | Incorrect VLAN assignment | Restored Fa0/3 to VLAN 30 | Successful |

All three controlled faults were successfully corrected and verified through connectivity testing.

## 7. Commands Practiced

- Cisco Router Commands


show ip interface brief
show ip route
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end


- Cisco Switch Commands


show vlan brief
configure terminal
interface fastEthernet 0/3
switchport access vlan 20
switchport access vlan 30
end


- PC Connectivity Testing


ipconfig
ping 192.168.30.10


## 8. Skills Demonstrated

- Troubleshooting IPv4 connectivity problems
- Identifying missing default gateways
- Diagnosing missing static routes
- Reading and interpreting routing tables
- Identifying incorrect VLAN assignments
- Configuring Cisco router static routes
- Correcting switch access-port VLAN assignments
- Performing before-and-after connectivity tests
- Verifying network recovery

## 9. Key Takeaways

This lab demonstrated the importance of systematically troubleshooting network connectivity.

A successful troubleshooting process involves:

1. Identifying the affected device and destination.
2. Checking IP addressing and default gateway settings.
3. Inspecting routing tables and VLAN assignments.
4. Identifying the underlying configuration problem.
5. Applying the appropriate corrective action.
6. Retesting connectivity to verify recovery.

