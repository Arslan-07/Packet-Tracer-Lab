# Lab 02: Basic LAN Setup Using a Cisco Switch

## 1. Overview

This lab demonstrates how to build a basic Local Area Network (LAN) using Cisco Packet Tracer.

Four PCs are connected to a Cisco Catalyst 2960 switch in a star topology. Static IPv4 addresses are configured on each PC to establish communication within the same local network.

Connectivity is verified using ICMP ping tests.

## 2. Learning Objectives

- Understand basic LAN architecture.
- Build a star topology using a network switch.
- Connect multiple end devices through a switch.
- Configure static IPv4 addresses.
- Understand network addresses and subnet masks.
- Learn the basic role of a Layer 2 switch.
- Verify connectivity using ICMP ping.
- Perform basic network troubleshooting.

## 3. Network Topology

**Topology Type:** Star Topology

**Devices Used:**

| Device | Quantity |
|---|---:|
| Cisco Catalyst 2960 Switch | 1 |
| PCs | 4 |
| Copper Straight-Through Cables | 4 |

All four PCs are connected to a central Cisco 2960 switch.

![Lab 02 Network Topology](lab-02-topology.png)

## 4. IP Addressing Scheme

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |
| PC2 | 192.168.1.3 | 255.255.255.0 |
| PC3 | 192.168.1.4 | 255.255.255.0 |

**Network Information:**

- Network Address: `192.168.1.0/24`
- Subnet Mask: `255.255.255.0`
- Default Gateway: Not required for communication within this LAN.
- IP Configuration: Static

All four PCs belong to the same IPv4 subnet.

## 5. Physical Connections

Each PC is connected to the Cisco 2960 switch using a Copper Straight-Through cable.

| End Device | Switch Interface |
|---|---|
| PC0 | Fa0/1 |
| PC1 | Fa0/2 |
| PC2 | Fa0/3 |
| PC3 | Fa0/4 |

## 6. Configuration Procedure

1. Open Cisco Packet Tracer.
2. Add one Cisco Catalyst 2960 switch.
3. Add four PCs to the workspace.
4. Connect each PC to the switch using Copper Straight-Through cables.
5. Open PC0 and navigate to Desktop → IP Configuration.
6. Assign IP address `192.168.1.1` with subnet mask `255.255.255.0`.
7. Configure the remaining PCs using their respective IP addresses.
8. Verify that all physical links become active.
9. Open the Command Prompt on PC0.
10. Perform ping tests to verify communication with all other PCs.

## 7. Connectivity Verification

Connectivity was tested from PC0 to all three destination PCs.

**Ping Commands:**

```bash
ping 192.168.1.2
ping 192.168.1.3
ping 192.168.1.4
```

**Connectivity Test Results:**

| Source | Destination | Result |
|---|---|---|
| PC0 | PC1 | Successful |
| PC0 | PC2 | Successful |
| PC0 | PC3 | Successful |

**Observed Result:**

- All three destination PCs responded successfully.
- ICMP connectivity was established.
- No packet loss was reported in the documented tests.

![Lab 02 Ping Verification](lab-02-ping-verification.png)

## 8. Role of the Network Switch

A Layer 2 switch connects multiple devices within a LAN.

Its main functions include:

- Learning source MAC addresses.
- Building and maintaining a MAC address table.
- Forwarding Ethernet frames based on destination MAC addresses.
- Filtering frames when the destination is known.
- Flooding unknown unicast and broadcast frames within the VLAN.

In this lab, the Cisco 2960 switch provides connectivity between all four PCs.

## 9. Troubleshooting

If a PC cannot communicate with another PC, check:

1. Physical Ethernet cable connections.
2. Switch interface status.
3. Correct IP address configuration.
4. Correct subnet mask.
5. Duplicate IP addresses.
6. Whether devices belong to the same VLAN.
7. Ping command and destination IP address.

## 10. Key Concepts Learned

- Local Area Network (LAN)
- Star topology
- Cisco Catalyst 2960 switch
- Layer 2 switching fundamentals
- Ethernet connectivity
- Static IPv4 addressing
- Subnet masks
- MAC address learning
- ICMP and ping
- Basic network troubleshooting

## 11. Lab Outcome

Successfully configured a basic LAN using one Cisco Catalyst 2960 switch and four PCs.

All four devices were assigned static IPv4 addresses within the same subnet, and successful connectivity was verified from PC0 to PC1, PC2, and PC3.

## 12. Project Files

**Cisco Packet Tracer Project:**

`CCNA_Lab_02_Basic_LAN_Setup.pkt`

**Tool:** Cisco Packet Tracer  
**Learning Path:** CCNA Networking Fundamentals  
**Author:** Arsalan Younis
