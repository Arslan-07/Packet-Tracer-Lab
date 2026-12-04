# Lab 05 – Default Gateway Configuration and Inter-Network Communication

## Overview

This lab focuses on understanding and configuring the Default Gateway in a network environment using Cisco Packet Tracer.

The practical demonstrates how devices communicate within the same local network and how a router enables communication between different IP networks.

Two separate LANs are connected through a Cisco 1941 router. Each PC is configured with a static IPv4 address, subnet mask, and the appropriate default gateway.

## Objectives

- Understand the purpose and functionality of a Default Gateway.
- Configure static IPv4 addresses on PCs.
- Configure router interfaces using Cisco IOS commands.
- Understand communication within the same subnet.
- Understand communication between different IP networks.
- Verify network connectivity using the `ping` command.
- Perform basic network troubleshooting.

## Network Topology

The network consists of two separate LANs connected through a Cisco 1941 router.

**Network Devices:**

- 1 × Cisco 1941 Router
- 2 × Cisco 2960 Switches
- 4 × End Devices (PCs)
- Copper Straight-Through Ethernet Cables

### Topology Diagram

![Default Gateway Network Topology](topology.png)

## IP Addressing Scheme

Two different IPv4 networks were configured.

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

### Router Interface Configuration

| Router Interface | IP Address | Connected Network |
|---|---|---|
| GigabitEthernet 0/0 | 192.168.1.1 | 192.168.1.0/24 |
| GigabitEthernet 0/1 | 192.168.2.1 | 192.168.2.0/24 |

## Understanding the Default Gateway

A Default Gateway is the router interface that a device uses to send traffic to destinations outside its local network.

For this lab:

- PC0 and PC1 belong to `192.168.1.0/24`.
- PC2 and PC3 belong to `192.168.2.0/24`.
- The gateway for the first network is `192.168.1.1`.
- The gateway for the second network is `192.168.2.1`.

**Example:**

When PC0 communicates with PC1, both devices are in the same subnet, so communication happens directly through the switch.

When PC0 communicates with PC2, the destination belongs to a different network. PC0 sends the traffic to its Default Gateway (`192.168.1.1`), and the router forwards it toward the destination network.

## Router Configuration

The Cisco 1941 router was configured with two Gigabit Ethernet interfaces to connect both LANs.

### Cisco IOS Commands

```cisco
enable
configure terminal

interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/1
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit

end

show ip interface brief
```

Both router interfaces were configured with their respective IP addresses and enabled using `no shutdown`.

**Routing Note:** Both networks are directly connected to the router. Therefore, the router automatically learns these connected networks, and no static routes are required for this topology.

## End Device Configuration

All four PCs were assigned static IPv4 addresses, subnet masks, and their respective Default Gateways.

### PC0 Configuration

- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

![PC0 IP Configuration](pc0-ip.png)

### PC1 Configuration

- IP Address: `192.168.1.11`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

![PC1 IP Configuration](pc1-ip.png)

### PC2 Configuration

- IP Address: `192.168.2.10`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.2.1`

![PC2 IP Configuration](pc2-ip.png)

### PC3 Configuration

- IP Address: `192.168.2.11`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.2.1`

![PC3 IP Configuration](pc3-ip.png)

## Connectivity Verification

Connectivity was verified using ICMP ping tests to confirm communication within and between both networks.

### Test 1: PC0 to PC1

```bash
ping 192.168.1.11
```

Result: Successful connectivity.

### Test 2: PC0 to PC2

```bash
ping 192.168.2.10
```

Result: Successful connectivity through the Default Gateway.

### Test 3: PC0 to PC3

```bash
ping 192.168.2.11
```

Result: Successful connectivity through the Default Gateway.

### Test 4: PC2 to PC0

```bash
ping 192.168.1.10
```

Result: Successful connectivity through the Default Gateway.

### Ping Test Results

| Source Device | Destination Device | Destination IP | Result |
|---|---|---|---|
| PC0 | PC1 | 192.168.1.11 | Successful |
| PC0 | PC2 | 192.168.2.10 | Successful |
| PC0 | PC3 | 192.168.2.11 | Successful |
| PC2 | PC0 | 192.168.1.10 | Successful |

### Connectivity Test Screenshot

![Connectivity Test Results](connectivity-test.png)

**Final Verification:** All four documented ping tests completed successfully with 0% packet loss.

## Key Learning Outcomes

Through this practical lab, I learned:

- The purpose and functionality of a Default Gateway.
- How to configure router interfaces using Cisco IOS commands.
- How to assign static IPv4 addresses to end devices.
- How devices communicate within the same subnet.
- How routers forward packets between different networks.
- The difference between local network communication and inter-network communication.
- How to verify network connectivity using ICMP ping tests.
- Basic network troubleshooting techniques.

## Tools and Devices Used

- Cisco Packet Tracer
- Cisco 1941 Router
- Cisco 2960 Switches
- Four PCs
- Copper Straight-Through Cables

## Lab Files

| File | Description |
|---|---|
| `Lab-05.pkt` | Complete Cisco Packet Tracer project |
| `topology.png` | Network topology diagram |
| `pc0-ip.png` | PC0 IP configuration |
| `pc1-ip.png` | PC1 IP configuration |
| `pc2-ip.png` | PC2 IP configuration |
| `pc3-ip.png` | PC3 IP configuration |
| `connectivity-test.png` | Ping connectivity verification |

## Lab Status

**Successfully Completed**

## Author

**Arslan Younis**

- GitHub: [Arslan-07](https://github.com/Arslan-07)
- Repository: [Packet-Tracer-Lab](https://github.com/Arslan-07/Packet-Tracer-Lab)
