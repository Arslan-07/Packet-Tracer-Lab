# Lab 07 – Communication Between Two Different Networks

**CCNA Practical Networking Lab | Cisco Packet Tracer**

## Overview

This lab focuses on configuring and establishing communication between two different IPv4 networks using a Cisco 1941 router.

Two separate LANs were created using Cisco 2960 switches. Each network was connected to a different router interface and assigned its own IPv4 addressing scheme.

The practical demonstrates how a router forwards traffic between different networks using directly connected routes and how end devices use their default gateways to reach remote networks.

## Objectives

- Create two separate LAN networks.
- Configure router interfaces with IPv4 addresses.
- Assign static IP addresses to PCs.
- Configure default gateways on end devices.
- Understand communication between different IP networks.
- Understand directly connected routes.
- Verify the router routing table using `show ip route`.
- Test inter-network connectivity using the `ping` command.
- Understand the role of ARP during initial communication.

## Network Topology

The topology consists of:

- 1 × Cisco 1941 Router (R1)
- 2 × Cisco 2960 Switches
- 2 × PCs (PC0 and PC1)
- Copper Straight-Through Cables

### Topology Diagram

![Network Topology](topology.png)

## IP Addressing Scheme

Two different IPv4 networks were configured.

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| R1 | G0/0 | 192.168.10.1 | 255.255.255.0 | N/A |
| PC0 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| R1 | G0/1 | 192.168.20.1 | 255.255.255.0 | N/A |
| PC1 | FastEthernet0 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

### Network Details

| Network | Network Address | Default Gateway |
|---|---|---|
| LAN 1 | 192.168.10.0/24 | 192.168.10.1 |
| LAN 2 | 192.168.20.0/24 | 192.168.20.1 |

## Router Configuration

The Cisco 1941 router was configured with two Gigabit Ethernet interfaces.

### Router Configuration – Part 1

![Router Configuration Part 1](router-configuration-1.png)

### Router Configuration – Part 2

![Router Configuration Part 2](router-configuration-2.png)

### Cisco IOS Configuration Commands

```cisco
enable
configure terminal

hostname R1

interface gigabitEthernet 0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

end
```

Both router interfaces were assigned their respective IP addresses and enabled using `no shutdown`.

## PC IP Configuration

Both PCs were configured with static IPv4 addresses, subnet masks, and default gateways.

### PC0 – Network 1

- IP Address: `192.168.10.11`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.10.1`

![PC0 IP Configuration](pc0-ip-configuration.png)

### PC1 – Network 2

- IP Address: `192.168.20.11`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.20.1`

![PC1 IP Configuration](pc1-ip-configuration.png)

## Routing Table Verification

The following Cisco IOS command was used to examine the router's routing table:

```cisco
show ip route
```

The routing table displayed the following directly connected networks:

| Route Code | Network | Interface |
|---|---|---|
| C | 192.168.10.0/24 | GigabitEthernet0/0 |
| C | 192.168.20.0/24 | GigabitEthernet0/1 |

**What does C mean?**

The letter `C` represents a Connected route. It means the network is directly connected to one of the router's active interfaces.

### Routing Table Screenshot

![Routing Table Verification](routing-table.png)

### Important Routing Concept

Both networks are directly connected to R1. Cisco IOS automatically adds directly connected networks to the routing table when the relevant interfaces are operational.

Therefore, no static routes or dynamic routing protocols were required for this particular topology.

## Connectivity Testing

Connectivity was tested from PC0 to PC1 using the `ping` command.

### PC0 to PC1

```bash
ping 192.168.20.11
```

**Result:** Successful communication between the two different networks.

### Connectivity Test Results

- Source Device: PC0
- Destination Device: PC1
- Destination IP: `192.168.20.11`
- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%

### Connectivity Verification Screenshot

![Connectivity Test](connectivity-test.png)

**Note:** The initial ping experienced a timeout. This can occur while ARP resolution takes place before successful communication. Subsequent ping tests were successful.

## How Does Communication Work?

When PC0 sends data to PC1:

1. PC0 identifies that `192.168.20.11` belongs to a different network.
2. PC0 forwards the packet to its default gateway, `192.168.10.1`.
3. Router R1 receives the packet through GigabitEthernet0/0.
4. R1 checks its routing table and finds `192.168.20.0/24` directly connected through GigabitEthernet0/1.
5. R1 forwards the packet toward PC1.
6. PC1 receives the packet in the destination network.

This process demonstrates how a router enables communication between different IPv4 networks.

## Key Learning Outcomes

Through this practical lab, I learned:

- How to create two separate LAN networks.
- How to configure router interfaces with IPv4 addresses.
- How to configure static IP addresses on PCs.
- How default gateways help devices reach remote networks.
- How routers forward packets between different networks.
- What directly connected routes are.
- How to examine a routing table using `show ip route`.
- Why static routes are not required for directly connected networks.
- How to verify inter-network communication using ICMP ping.
- How ARP resolution can affect the first ping attempt.

## Important Cisco IOS Commands Practiced

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `hostname R1` | Configure router hostname |
| `interface g0/0` | Enter interface configuration mode |
| `ip address` | Assign an IPv4 address |
| `no shutdown` | Enable router interface |
| `show ip interface brief` | Verify interface status |
| `show ip route` | Display the routing table |
| `show running-config` | Display current configuration |

## Tools and Technologies Used

- Cisco Packet Tracer
- Cisco 1941 Router
- Cisco 2960 Switches
- Cisco IOS CLI
- IPv4 Addressing
- ICMP Ping

## Lab Files

| File | Description |
|---|---|
| `Lab-07.pkt` | Complete Packet Tracer project |
| `topology.png` | Network topology |
| `router-configuration-1.png` | Router configuration, Part 1 |
| `router-configuration-2.png` | Router configuration, Part 2 |
| `pc0-ip-configuration.png` | PC0 IP configuration |
| `pc1-ip-configuration.png` | PC1 IP configuration |
| `routing-table.png` | Router routing table verification |
| `connectivity-test.png` | Inter-network connectivity test |

## Author

**Arslan Younis**

GitHub: [Arslan-07](https://github.com/Arslan-07)

Repository: [Packet-Tracer-Lab](https://github.com/Arslan-07/Packet-Tracer-Lab)
