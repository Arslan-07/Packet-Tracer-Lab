# Lab 12 — Equal Subnetting and Router-on-a-Stick Inter-VLAN Routing

## Overview

This lab demonstrates how to divide a `/24` IPv4 network into four equal `/26` subnets and implement a VLAN-based network using Cisco Packet Tracer.

The network consists of four departments: **ADMIN, HR, IT, and SALES**. Each department is assigned a separate VLAN and IP subnet. Inter-VLAN communication is enabled using the Router-on-a-Stick configuration.

The lab focuses on practical subnetting, VLAN creation, trunk configuration, router subinterfaces, IP addressing, and end-to-end connectivity verification.

## Objectives

- Understand equal subnetting using a `/24` network.
- Divide one network into four equal `/26` subnets.
- Calculate network IDs, usable host ranges, and broadcast addresses.
- Create and configure VLANs on Cisco switches.
- Assign access ports to the appropriate VLANs.
- Configure 802.1Q trunk links.
- Implement Router-on-a-Stick inter-VLAN routing.
- Configure IP addresses and default gateways on end devices.
- Verify network connectivity using ping commands.
- Examine router interfaces and the IP routing table.

## Network Topology

![Lab 12 Network Topology](Topology%20%2B%20Subnetting%20Table.png)

**Network design:**
- 1 Router (R1)
- 1 Central Switch (C_SW)
- 4 Access Switches (SW01, SW02, SW03, SW04)
- 8 PCs
- 4 VLANs
- 4 Equal Subnets

Each access switch connects two PCs belonging to the same department. The access switches connect to the central switch through trunk links. The central switch connects to R1, which provides inter-VLAN routing.

## Subnetting Design

**Original Network:** `192.168.1.0/24`

**New Subnet Mask:** `255.255.255.192`

**New Prefix:** `/26`

### Subnetting Calculation

| Parameter | Value |
|---|---|
| Original prefix | /24 |
| New prefix | /26 |
| Borrowed bits | 2 |
| Number of subnets | 4 |
| Addresses per subnet | 64 |
| Usable hosts per subnet | 62 |
| Subnet mask | 255.255.255.192 |
| Block size | 64 |

### Subnet Allocation Table

| VLAN | Department | Network ID | Usable Host Range | Broadcast Address | Gateway |
|---|---|---|---|---|---|
| 10 | ADMIN | 192.168.1.0/26 | 192.168.1.1 – 192.168.1.62 | 192.168.1.63 | 192.168.1.1 |
| 20 | HR | 192.168.1.64/26 | 192.168.1.65 – 192.168.1.126 | 192.168.1.127 | 192.168.1.65 |
| 30 | IT | 192.168.1.128/26 | 192.168.1.129 – 192.168.1.190 | 192.168.1.191 | 192.168.1.129 |
| 40 | SALES | 192.168.1.192/26 | 192.168.1.193 – 192.168.1.254 | 192.168.1.255 | 192.168.1.193 |

## VLAN and Switch Assignment

| Switch | Department | VLAN ID | PC Access Ports |
|---|---|---|---|
| SW01 | ADMIN | 10 | Fa0/1, Fa0/2 |
| SW02 | HR | 20 | Fa0/1, Fa0/2 |
| SW03 | SALES | 40 | Fa0/1, Fa0/2 |
| SW04 | IT | 30 | Fa0/1, Fa0/2 |

**Trunk Connections:**
- C_SW Fa0/1–Fa0/4 connect to the four access switches.
- C_SW Gi0/1 connects to R1.
- Each access switch uses Fa0/3 as its uplink trunk port.
- Trunk encapsulation: IEEE 802.1Q.

## End Device IP Addressing

Subnet mask for all PCs: `255.255.255.192`

| Department | VLAN | Device | IPv4 Address | Default Gateway |
|---|---|---|---|---|
| ADMIN | 10 | PC1 | 192.168.1.2 | 192.168.1.1 |
| ADMIN | 10 | PC2 | 192.168.1.3 | 192.168.1.1 |
| HR | 20 | PC1 | 192.168.1.66 | 192.168.1.65 |
| HR | 20 | PC2 | 192.168.1.67 | 192.168.1.65 |
| IT | 30 | PC1 | 192.168.1.130 | 192.168.1.129 |
| IT | 30 | PC2 | 192.168.1.131 | 192.168.1.129 |
| SALES | 40 | PC1 | 192.168.1.194 | 192.168.1.193 |
| SALES | 40 | PC2 | 192.168.1.195 | 192.168.1.193 |

## Router-on-a-Stick Configuration

Router R1 uses one physical interface, `GigabitEthernet0/0`, with four logical subinterfaces.

Each subinterface is configured with 802.1Q encapsulation and the corresponding VLAN ID.

| Subinterface | VLAN | Gateway IP |
|---|---|---|
| G0/0.10 | 10 | 192.168.1.1/26 |
| G0/0.20 | 20 | 192.168.1.65/26 |
| G0/0.30 | 30 | 192.168.1.129/26 |
| G0/0.40 | 40 | 192.168.1.193/26 |

### Configuration Commands

```cisco
enable
configure terminal

interface gigabitEthernet 0/0
no shutdown
exit

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.1.1 255.255.255.192
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.1.65 255.255.255.192
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.1.129 255.255.255.192
exit

interface gigabitEthernet 0/0.40
encapsulation dot1Q 40
ip address 192.168.1.193 255.255.255.192
exit

end
copy running-config startup-config
```

## Switch Configuration Concepts

The following configurations were implemented:

- Created VLANs 10, 20, 30, and 40.
- Assigned PC-facing access ports to their respective department VLANs.
- Configured access-switch uplinks as 802.1Q trunk ports.
- Configured central-switch connections as trunk ports.
- Allowed VLAN traffic across the trunk links.

### Important Commands for Verification

```cisco
show vlan brief
show interfaces trunk
```

## Verification and Testing

Network verification was performed using Cisco IOS show commands and end-device ping tests.

### Router Interface Verification

Command:

```cisco
show ip interface brief
```

**Verified results:**
- G0/0.10 — UP/UP
- G0/0.20 — UP/UP
- G0/0.30 — UP/UP
- G0/0.40 — UP/UP

All four router subinterfaces were operational.

### Routing Table Verification

Command:

```cisco
show ip route
```

The routing table confirmed four directly connected `/26` networks:

- 192.168.1.0/26
- 192.168.1.64/26
- 192.168.1.128/26
- 192.168.1.192/26

These networks were reachable through their respective router subinterfaces.

### Switch Verification

The following were verified:
- VLAN creation and status.
- Correct access-port assignments.
- 802.1Q trunk operation.
- Active VLANs on trunk links.
- Spanning Tree forwarding state.

### End-to-End Connectivity Testing

Ping testing was performed from **ADMIN-PC1 (192.168.1.2)** to the other seven PCs and its default gateway.

**Ping Verification 1:**

| Destination | Device | Result |
|---|---|---|
| 192.168.1.3 | ADMIN-PC2 | 4/4 successful |
| 192.168.1.66 | HR-PC1 | 4/4 successful |
| 192.168.1.67 | HR-PC2 | 4/4 successful |
| 192.168.1.130 | IT-PC1 | 4/4 successful |

**Ping Verification 2:**

| Destination | Device | Result |
|---|---|---|
| 192.168.1.131 | IT-PC2 | 4/4 successful |
| 192.168.1.194 | SALES-PC1 | 4/4 successful |
| 192.168.1.195 | SALES-PC2 | 4/4 successful |
| 192.168.1.1 | ADMIN Gateway | 4/4 successful |

**Final Connectivity Result:**
- 8 destinations tested.
- All tests successful.
- 0% packet loss in every test.

## Screenshots and Evidence

### 1. Network Topology and Subnetting

![Topology and Subnetting](Topology%20%2B%20Subnetting%20Table.png)

### 2. Router Verification

| Verification | Screenshot |
|---|---|
| Router Interfaces | [Router-Interface-Verification.png](Router-Interface-Verification.png) |
| Router Routing Table | [Router-Routing-Table.png](Router-Routing-Table.png) |

### 3. Central Switch Verification

| Verification | Screenshot |
|---|---|
| VLAN Verification | [C-SW-VLAN-Verification.png](C-SW-VLAN-Verification.png) |
| Trunk Verification | [C-SW-Trunk-Verification.png](C-SW-Trunk-Verification.png) |

### 4. Access Switch Verification

| Switch | VLAN Verification | Trunk Verification |
|---|---|---|
| SW01 – ADMIN | [VLAN](SW01-ADMIN-Verification.png) | [Trunk](SW01-ADMIN-Trunk-Verification.png) |
| SW02 – HR | [VLAN](SW02-HR-Verification.png) | [Trunk](SW02-HR-Trunk-Verification.png) |
| SW03 – SALES | [VLAN](SW03-SALES-Verification.png) | [Trunk](SW03-SALES-Trunk-Verification.png) |
| SW04 – IT | [VLAN](SW04-IT-Verification.png) | [Trunk](SW04-IT-Trunk-Verification.png) |

### 5. PC IP Configurations

| Department | PC1 | PC2 |
|---|---|---|
| ADMIN | [ADMIN-PC1](ADMIN-PC1.png) | [ADMIN-PC2](ADMIN-PC2.png) |
| HR | [HR-PC1](HR-PC1.png) | [HR-PC2](HR-PC2.png) |
| IT | [IT-PC1](IT-PC1.png) | [IT-PC2](IT-PC2.png) |
| SALES | [SALES-PC1](SALES-PC1.png) | [SALES-PC2](SALES-PC2.png) |

### 6. Connectivity Verification

- [Ping Verification 1](Ping-Verification-1.png)
- [Ping Verification 2](Ping-Verification-2.png)

## Project Files

```text
Lab-12/
│
├── Lab-12.pkt
├── README.md
│
├── Topology + Subnetting Table.png
│
├── Router-Interface-Verification.png
├── Router-Routing-Table.png
│
├── C-SW-VLAN-Verification.png
├── C-SW-Trunk-Verification.png
│
├── SW01-ADMIN-Verification.png
├── SW01-ADMIN-Trunk-Verification.png
├── SW02-HR-Verification.png
├── SW02-HR-Trunk-Verification.png
├── SW03-SALES-Verification.png
├── SW03-SALES-Trunk-Verification.png
├── SW04-IT-Verification.png
├── SW04-IT-Trunk-Verification.png
│
├── ADMIN-PC1.png
├── ADMIN-PC2.png
├── HR-PC1.png
├── HR-PC2.png
├── IT-PC1.png
├── IT-PC2.png
├── SALES-PC1.png
├── SALES-PC2.png
│
├── Ping-Verification-1.png
└── Ping-Verification-2.png
```

## Key Learning Outcomes

Through this lab, I gained practical experience in:

- IPv4 equal subnetting and `/26` subnet calculations.
- Department-based VLAN segmentation.
- Access and trunk port configuration.
- IEEE 802.1Q VLAN tagging.
- Router-on-a-Stick inter-VLAN routing.
- Router subinterface configuration.
- Routing table interpretation.
- End-to-end network connectivity testing.
- Network verification and documentation.

## Tools Used

- Cisco Packet Tracer
- Cisco IOS CLI
- GitHub

---

**Lab Status:** Completed and connectivity verified.

**Learning Approach:** Learn → Configure → Verify → Troubleshoot → Document.

