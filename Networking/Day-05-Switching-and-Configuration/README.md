# Week 16 – Day 5: Switching and VLAN Configuration

## Lab Information
- Lab ID: NET-1605
- Platform: Cisco Packet Tracer
- Switches: Cisco Catalyst 2960 (2)
- End Devices: 4 PCs
- Focus: VLAN configuration, access ports, trunk links, and inter-VLAN communication.

## 1. Lab Objectives

- Create and configure VLANs.
- Assign switch ports to specific VLANs.
- Configure 802.1Q trunk links between switches.
- Verify connectivity between devices in the same VLAN.
- Test communication between different VLANs.
- Understand the purpose of inter-VLAN routing.

## 2. Network Topology

The lab consisted of two Cisco 2960 switches connected through FastEthernet0/24.

Each switch connected to two PCs.

Network layout:
- SW1 connected to PC-A and PC-B.
- SW2 connected to PC-C and PC-D.
- SW1 and SW2 connected through an 802.1Q trunk.

## 3. VLAN Configuration

Created two VLANs on both switches.

| VLAN ID | VLAN Name | Purpose |
|---|---|---|
| 10 | IT_SUPPORT | IT support network |
| 20 | CYBERSECURITY | Cybersecurity network |

Commands used:
enable
configure terminal
vlan 10
name IT_SUPPORT
vlan 20
name CYBERSECURITY
end
show vlan brief

Both switches displayed VLAN 10 and VLAN 20 as active.

## 4. Access Port Assignments

Configured the following access ports:

| Switch | Port | Connected PC | VLAN |
|---|---|---|---|
| SW1 | Fa0/1 | PC-A | 10 |
| SW1 | Fa0/2 | PC-B | 20 |
| SW2 | Fa0/1 | PC-C | 10 |
| SW2 | Fa0/2 | PC-D | 20 |

Used the following configuration pattern:
interface fastEthernet 0/1
switchport mode access
switchport access vlan 10

For VLAN 20, assigned the appropriate port using:
interface fastEthernet 0/2
switchport mode access
switchport access vlan 20

## 5. Trunk Configuration

Configured FastEthernet0/24 on both switches as trunk ports.
enable
configure terminal
interface fastEthernet 0/24
switchport mode trunk
end

Verified using:
show interfaces trunk

Observed results on both switches:

| Setting | Result |
|---|---|
| Port | Fa0/24 |
| Mode | on |
| Encapsulation | 802.1Q |
| Status | trunking |
| Native VLAN | 1 |
| Active VLANs | 1, 10, 20 |

Both switches showed VLAN 10 and VLAN 20 in the spanning-tree forwarding state.

## 6. PC IP Address Configuration

Configured static IPv4 addresses on all four PCs.

| PC | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC-A | 10 | 192.168.10.10 | 255.255.255.0 |
| PC-B | 20 | 192.168.20.10 | 255.255.255.0 |
| PC-C | 10 | 192.168.10.11 | 255.255.255.0 |
| PC-D | 20 | 192.168.20.11 | 255.255.255.0 |

Default gateways were left blank because inter-VLAN routing was not configured.

## 7. Connectivity Testing

- Test 1: VLAN 10 communication

Source: PC-A – 192.168.10.10

Destination: PC-C – 192.168.10.11

Command:
ping 192.168.10.11

Observed result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 0 ms (rounded)

Result: Successful communication between devices in VLAN 10 across the two switches.

- Test 2: VLAN 20 communication

Source: PC-B – 192.168.20.10

Destination: PC-D – 192.168.20.11

Command:
ping 192.168.20.11

Observed result:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%
- Average response time: 0 ms (rounded)

Result: Successful communication between devices in VLAN 20 across the two switches.

- Test 3: Inter-VLAN communication

Source: PC-A – 192.168.10.10

Destination: PC-B – 192.168.20.10

Command:
ping 192.168.20.10

Observed result:
- Packets sent: 4
- Packets received: 0
- Packet loss: 100%

Result: Communication between VLAN 10 and VLAN 20 was unsuccessful.

No router or Layer 3 switch was configured for inter-VLAN routing during this lab.

## 8. Technical Findings

The lab demonstrated that:

1. VLANs provide logical separation within a switched network.
2. Access ports associate connected devices with specific VLANs.
3. 802.1Q trunk links carry traffic for multiple VLANs between switches.
4. Devices within the same VLAN successfully communicated across the trunk.
5. Devices in different IP subnets required Layer 3 routing to communicate.

The inter-VLAN ping failure was consistent with the absence of configured inter-VLAN routing.

## 9. Skills Demonstrated

- Cisco switch CLI configuration
- VLAN creation and naming
- Access port configuration
- IEEE 802.1Q trunking
- VLAN membership verification
- Basic network topology design
- IPv4 addressing
- Ping-based connectivity testing
- Basic network troubleshooting
- Understanding Layer 2 switching and Layer 3 routing

## 10. Conclusion

Successfully configured two Cisco 2960 switches with VLAN 10 and VLAN 20.

Configured access ports and an 802.1Q trunk between the switches. Verified successful communication between devices within the same VLAN.

Testing also demonstrated that communication between separate VLANs was unsuccessful without inter-VLAN routing.

This lab provided practical experience with Cisco switching, VLAN segmentation, trunk configuration, and network connectivity verification.

