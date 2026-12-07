# CCNA Lab 13 – VLSM Subnetting

![Cisco](https://img.shields.io/badge/Cisco-Packet_Tracer-049FD9?logo=cisco&logoColor=white)
![Networking](https://img.shields.io/badge/Networking-VLSM-blue)
![VLAN](https://img.shields.io/badge/Technology-VLAN-green)
![Routing](https://img.shields.io/badge/Routing-Inter--VLAN-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)
# Lab 13 — VLSM Subnetting and Inter-VLAN Routing

![Cisco Packet Tracer](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer-blue)
![Networking](https://img.shields.io/badge/Domain-Computer%20Networking-orange)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Lab Overview

This lab demonstrates **Variable Length Subnet Masking (VLSM)** using Cisco Packet Tracer.

The objective is to divide a parent network into multiple subnets of different sizes according to the host requirements of eight departments.

VLANs, trunking, and Router-on-a-Stick are configured to provide communication between different departments.

The lab focuses on efficient IPv4 address allocation, network segmentation, inter-VLAN routing, and connectivity verification.

## 2. Network Requirements

The network consists of eight departments with different host requirements.

| Department | VLAN ID | Required Hosts |
|---|---:|---:|
| ADMIN | 10 | 100 |
| HR | 20 | 50 |
| IT | 30 | 25 |
| ACCOUNTS | 40 | 20 |
| SALES | 50 | 12 |
| SUPPORT | 60 | 10 |
| CCTV | 70 | 5 |
| MANAGEMENT | 80 | 2 |

**Parent Network:** `192.168.0.0/23`

**Parent Subnet Mask:** `255.255.254.0`

## 3. VLSM Subnetting

VLSM allows different subnet masks to be used within the same parent network according to the number of required hosts.

Subnets were allocated from the largest host requirement to the smallest to minimize IP address wastage.

### VLSM Subnetting Table

| Department | VLAN | Network Address | Prefix | Subnet Mask | Usable IP Range | Broadcast Address |
|---|---:|---|---|---|---|---|
| ADMIN | 10 | 192.168.0.0 | /25 | 255.255.255.128 | 192.168.0.1 – 192.168.0.126 | 192.168.0.127 |
| HR | 20 | 192.168.0.128 | /26 | 255.255.255.192 | 192.168.0.129 – 192.168.0.190 | 192.168.0.191 |
| IT | 30 | 192.168.0.192 | /27 | 255.255.255.224 | 192.168.0.193 – 192.168.0.222 | 192.168.0.223 |
| ACCOUNTS | 40 | 192.168.0.224 | /27 | 255.255.255.224 | 192.168.0.225 – 192.168.0.254 | 192.168.0.255 |
| SALES | 50 | 192.168.1.0 | /28 | 255.255.255.240 | 192.168.1.1 – 192.168.1.14 | 192.168.1.15 |
| SUPPORT | 60 | 192.168.1.16 | /28 | 255.255.255.240 | 192.168.1.17 – 192.168.1.30 | 192.168.1.31 |
| CCTV | 70 | 192.168.1.32 | /29 | 255.255.255.248 | 192.168.1.33 – 192.168.1.38 | 192.168.1.39 |
| MANAGEMENT | 80 | 192.168.1.40 | /30 | 255.255.255.252 | 192.168.1.41 – 192.168.1.42 | 192.168.1.43 |

### Subnetting Summary

| Prefix | Total Addresses | Usable Hosts |
|---|---:|---:|
| /25 | 128 | 126 |
| /26 | 64 | 62 |
| /27 | 32 | 30 |
| /28 | 16 | 14 |
| /29 | 8 | 6 |
| /30 | 4 | 2 |

## 4. Network Topology

The lab uses the following network devices:

- 1 Cisco 1941 Router
- 1 Cisco 2960 Switch
- 8 PCs (one representative PC for each department)

The router connects to the central switch through an 802.1Q trunk link.

**Router Interface:** GigabitEthernet0/0  
**Switch Interface:** GigabitEthernet0/1

### Network Topology Diagram

![Lab 13 Network Topology](topology.png)

## 5. VLAN Configuration

Eight VLANs were created on the Cisco 2960 switch.

| VLAN ID | VLAN Name | Switch Access Port |
|---:|---|---|
| 10 | ADMIN | Fa0/1 |
| 20 | HR | Fa0/2 |
| 30 | IT | Fa0/3 |
| 40 | ACCOUNTS | Fa0/4 |
| 50 | SALES | Fa0/5 |
| 60 | SUPPORT | Fa0/6 |
| 70 | CCTV | Fa0/7 |
| 80 | MANAGEMENT | Fa0/8 |

Each PC is connected to an access port assigned to its respective department VLAN.

## 6. Trunk Configuration

The connection between the router and switch was configured as an IEEE 802.1Q trunk.

### Switch Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30,40,50,60,70,80
no shutdown

end
```

All eight VLANs were reported as allowed, active, and forwarding on the trunk.

## 7. Router-on-a-Stick Configuration

Router-on-a-Stick was implemented using eight logical subinterfaces on the router's physical GigabitEthernet0/0 interface.

Each subinterface uses 802.1Q encapsulation with its corresponding VLAN ID.

### Router Configuration

```cisco
enable
configure terminal

interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.0.1 255.255.255.128
exit

interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.0.129 255.255.255.192
exit

interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.0.193 255.255.255.224
exit

interface gigabitEthernet 0/0.40
encapsulation dot1Q 40
ip address 192.168.0.225 255.255.255.224
exit

interface gigabitEthernet 0/0.50
encapsulation dot1Q 50
ip address 192.168.1.1 255.255.255.240
exit

interface gigabitEthernet 0/0.60
encapsulation dot1Q 60
ip address 192.168.1.17 255.255.255.240
exit

interface gigabitEthernet 0/0.70
encapsulation dot1Q 70
ip address 192.168.1.33 255.255.255.248
exit

interface gigabitEthernet 0/0.80
encapsulation dot1Q 80
ip address 192.168.1.41 255.255.255.252
exit

end
```

The first usable IP address of each subnet was assigned as its default gateway.

## 8. PC IP Addressing

Each department PC was configured with an IPv4 address, subnet mask, and default gateway according to its allocated VLSM subnet.

| PC | Department | IPv4 Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC-ADMIN | ADMIN | 192.168.0.2 | 255.255.255.128 | 192.168.0.1 |
| PC-HR | HR | 192.168.0.130 | 255.255.255.192 | 192.168.0.129 |
| PC-IT | IT | 192.168.0.194 | 255.255.255.224 | 192.168.0.193 |
| PC-ACCOUNTS | ACCOUNTS | 192.168.0.226 | 255.255.255.224 | 192.168.0.225 |
| PC-SALES | SALES | 192.168.1.2 | 255.255.255.240 | 192.168.1.1 |
| PC-SUPPORT | SUPPORT | 192.168.1.18 | 255.255.255.240 | 192.168.1.17 |
| PC-CCTV | CCTV | 192.168.1.34 | 255.255.255.248 | 192.168.1.33 |
| PC-MANAGEMENT | MANAGEMENT | 192.168.1.42 | 255.255.255.252 | 192.168.1.41 |

## 9. Connectivity Testing

Connectivity was tested using the `ping` command from PC-ADMIN to its default gateway and all other department PCs.

### Connectivity Test Results

| Destination IP | Destination | Result |
|---|---|---|
| 192.168.0.1 | ADMIN Gateway | Successful |
| 192.168.0.130 | HR | Successful |
| 192.168.0.194 | IT | Successful |
| 192.168.0.226 | ACCOUNTS | Successful |
| 192.168.1.2 | SALES | Successful |
| 192.168.1.18 | SUPPORT | Successful |
| 192.168.1.34 | CCTV | Successful |
| 192.168.1.42 | MANAGEMENT | Successful |

**Final Result:** All tested destinations responded successfully with 0% packet loss.

### Ping Test Evidence

**Ping Test 1**

![Ping Test 1](ping-test-1.png)

**Ping Test 2**

![Ping Test 2](ping-test-2.png)

**Ping Test 3**

![Ping Test 3](ping-test-3.png)

**Ping Test 4**

![Ping Test 4](ping-test-4.png)

## 10. Routing Table Verification

The router routing table was inspected using:

```cisco
show ip route
```

The routing table confirmed that all eight department networks appeared as directly connected routes (C), with their respective local interface routes (L).

### Routing Table Evidence

![Router Routing Table](routing-table.png)

## 11. Verification Commands

The following commands were used to inspect and verify network configuration.

### Router Commands

```cisco
show ip interface brief
show ip route
```

### Switch Commands

```cisco
show vlan brief
show interfaces trunk
```

### PC Command

```cmd
ping <destination-ip>
```

## 12. Skills Learned

Through this lab, I gained practical experience in:

- IPv4 subnetting and VLSM calculations.
- Network ID, usable IP range, and broadcast address identification.
- Efficient IP address allocation.
- VLAN creation and access-port assignment.
- Trunk port configuration.
- IEEE 802.1Q VLAN tagging.
- Router-on-a-Stick configuration.
- Inter-VLAN routing.
- Default gateway configuration.
- Routing table verification.
- Network connectivity testing and troubleshooting.
- Network documentation.

## 13. Lab Conclusion

Successfully designed and implemented an eight-department network using VLSM subnetting, VLAN segmentation, trunking, and Router-on-a-Stick inter-VLAN routing in Cisco Packet Tracer.

The eight department networks were allocated according to their host requirements. Router subinterfaces and VLAN configurations were implemented, and connectivity testing confirmed successful communication between the tested departments.

**Lab Status:** Completed Successfully.

**Learning Approach:** Learn → Configure → Verify → Troubleshoot → Document.
