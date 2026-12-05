- Week 16 – Day 6: Routing Fundamentals and Static Routes

Lab ID: NET-1606  
Category: Networking Fundamentals  
Platform: Cisco Packet Tracer  
Devices: Cisco 2960 Switches, Cisco Routers, PCs

 1. Lab Objective

The objective of this lab was to configure inter-VLAN routing using router-on-a-stick, connect two routers through a point-to-point network, configure static routes, and verify end-to-end connectivity between separate networks.

 2. Network Topology

The lab extended the Week 16 Day 5 switching and VLAN topology.

- SW1 and SW2 are connected through an 802.1Q trunk.
- R1 provides inter-VLAN routing for VLAN 10 and VLAN 20.
- R1 and R2 communicate through a point-to-point network.
- R2 provides connectivity to a separate remote LAN in VLAN 30.

- Network Diagram


 PC-A                 PC-B
 VLAN 10              VLAN 20
    |                    |
   SW1------------------SW2
    |   Fa0/24 Trunk     | 
    |                    |
   R1                    PC-E
    |                    VLAN 30
    |                    |
    +------ R2 ----------+
          Remote LAN


*The diagram is a simplified logical representation of the configured network.*

 3. IP Addressing Plan

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | G0/1.10 | 192.168.10.1 | 255.255.255.0 |
| R1 | G0/1.20 | 192.168.20.1 | 255.255.255.0 |
| R1 | G0/0 | 10.0.0.1 | 255.255.255.252 |
| R2 | G0/0 | 10.0.0.2 | 255.255.255.252 |
| R2 | G0/1 | 192.168.30.1 | 255.255.255.0 |
| PC-A | NIC | 192.168.10.10 | 255.255.255.0 |
| PC-B | NIC | 192.168.20.10 | 255.255.255.0 |
| PC-E | NIC | 192.168.30.10 | 255.255.255.0 |

- Default Gateways

- VLAN 10: 192.168.10.1
- VLAN 20: 192.168.20.1
- VLAN 30: 192.168.30.1

 4. VLAN Configuration

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | IT_SUPPORT | IT support network |
| 20 | CYBERSECURITY | Cybersecurity network |
| 30 | REMOTE_LAN | Remote LAN behind R2 |

SW1 and SW2 retained the existing VLAN 10 and VLAN 20 configuration. VLAN 30 was created on SW2 for the remote LAN.

The SW1–SW2 connection remained an 802.1Q trunk.

 5. Router-on-a-Stick Configuration

R1 used subinterfaces on GigabitEthernet0/1 to route traffic between VLAN 10 and VLAN 20.

- VLAN 10
interface GigabitEthernet0/1.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

- VLAN 20
interface GigabitEthernet0/1.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

The parent interface was enabled with `no shutdown`.

 6. Router-to-Router Configuration

R1 and R2 were connected through the 10.0.0.0/30 point-to-point network.

- R1
interface GigabitEthernet0/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown

- R2
interface GigabitEthernet0/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown

The second ping test from R1 to R2 succeeded with 5 out of 5 replies.

 7. Static Route Configuration

- R1 – Route to the Remote LAN
ip route 192.168.30.0 255.255.255.0 10.0.0.2

Verified routing table entry:
S 192.168.30.0/24 [1/0] via 10.0.0.2

- R2 – Return Routes to VLAN 10 and VLAN 20

ip route 192.168.10.0 255.255.255.0 10.0.0.1
ip route 192.168.20.0 255.255.255.0 10.0.0.1

Verified routing table entries:

S 192.168.10.0/24 [1/0] via 10.0.0.1
S 192.168.20.0/24 [1/0] via 10.0.0.1

 8. Connectivity Testing and Results

The following connectivity tests were performed.

| Source | Destination | Packets Received | Packet Loss |
|---|---|---:|---:|
| PC-A | PC-B | 4/4 | 0% on repeat |
| R1 | R2 | 5/5 | 0% on repeat |
| PC-A | PC-E | 4/4 | 0% |
| PC-B | PC-E | 4/4 | 0% |
| PC-E | PC-A | 4/4 | 0% |
| PC-E | PC-B | 4/4 | 0% |

- Observations

- Initial PC-A to PC-B test experienced one timeout, followed by three successful replies.
- A repeat test completed with four successful replies.
- Initial R1 to R2 test received four of five replies.
- A repeat test completed with five successful replies.
- End-to-end connectivity between VLAN 10, VLAN 20, and the remote LAN was verified in both directions.

 9. Skills Demonstrated

- Cisco IOS interface configuration
- VLAN segmentation
- 802.1Q trunking
- Router-on-a-stick configuration
- IPv4 addressing
- Point-to-point network configuration
- Static route configuration
- Routing table interpretation
- Default gateway configuration
- End-to-end network troubleshooting
- ICMP connectivity verification

 10. Configuration Persistence

The following command was used on both routers to save configurations:
-wr
-copy running-config startup-config

The user confirmed the save operation on both devices.

 11. Key Takeaway

This lab demonstrated how routers connect separate IP networks, how router-on-a-stick enables communication between VLANs, and how static routes provide paths to remote networks.

It also demonstrated the importance of configuring return routes to support bidirectional communication.
