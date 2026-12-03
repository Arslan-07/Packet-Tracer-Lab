# Lab 03: Static IP Addressing and DHCP Configuration

## Overview

This lab demonstrates how to configure static IP addressing and Dynamic Host Configuration Protocol (DHCP) on two separate LAN networks connected through a Cisco 1941 router.

The first LAN uses manually configured static IP addresses, while the second LAN uses DHCP to automatically assign IP addresses to client PCs.

The router provides communication between both networks and acts as the default gateway for each LAN.

## Learning Objectives

- Understand static IP addressing and DHCP.
- Configure router interfaces with IPv4 addresses.
- Configure a DHCP pool on a Cisco router.
- Exclude specific IP addresses from DHCP allocation.
- Configure default gateways.
- Verify DHCP address assignments.
- Test communication between two different networks.

## Network Topology

The lab consists of:

- 1 Cisco 1941 Router
- 2 Cisco 2960 Switches
- 6 PCs
- 2 Separate LAN Networks

### Network Architecture

| Network | Addressing Method | Subnet |
|---|---|---|
| LAN 1 | Static IP | 192.168.1.0/24 |
| LAN 2 | DHCP | 192.168.2.0/24 |

![Network Topology](topology.png)

## IP Addressing Configuration

### LAN 1 – Static IP Addressing

The first LAN uses manually configured IP addresses.

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| Router R1 (G0/0) | 192.168.1.1 | 255.255.255.0 | — |
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| PC2 | 192.168.1.12 | 255.255.255.0 | 192.168.1.1 |

![Static IP Configuration](static-ip.png)

### LAN 2 – DHCP Addressing

The second LAN receives IP addresses automatically from the router's DHCP server.

| Device | Assigned IP Address | Addressing Method |
|---|---|---|
| Router R1 (G0/1) | 192.168.2.1 | Static |
| PC3 | 192.168.2.11 | DHCP |
| PC4 | 192.168.2.12 | DHCP |
| PC5 | 192.168.2.13 | DHCP |

Subnet Mask: `255.255.255.0`

Default Gateway: `192.168.2.1`

![DHCP Configuration](dhcp.png)

## Router Configuration

### Step 1: Configure Router Interfaces

Configure both router interfaces with their respective IP addresses.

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
```

### Step 2: Configure DHCP

Exclude addresses from `192.168.2.1` to `192.168.2.10` so the DHCP server does not assign them to clients.

```cisco
ip dhcp excluded-address 192.168.2.1 192.168.2.10

ip dhcp pool LAN2
network 192.168.2.0 255.255.255.0
default-router 192.168.2.1
exit
```

### Step 3: Configure PCs

**LAN 1:**
- Open each PC's Desktop tab.
- Select IP Configuration.
- Enter the assigned static IP address.
- Set the subnet mask to `255.255.255.0`.
- Set the default gateway to `192.168.1.1`.

**LAN 2:**
- Open each PC's Desktop tab.
- Select IP Configuration.
- Select DHCP.
- Verify that each PC receives an IP address automatically.

## Verification and Testing

### Step 1: Verify Router Interfaces

```cisco
show ip interface brief
```

Check that both router interfaces are operational (`up/up`).

### Step 2: Verify DHCP Configuration

```cisco
show ip dhcp pool
show ip dhcp binding
```

Confirm that the DHCP server has assigned the expected IP addresses.

### Step 3: Test Network Connectivity

From PC3, open Command Prompt and test communication with a PC in LAN 1.

```bash
ping 192.168.1.1
ping 192.168.1.10
ping 192.168.2.12
```

Successful replies confirm connectivity between the two LAN networks.

![Connectivity Test](connectivity-test.png)

## Troubleshooting

If connectivity or DHCP assignment fails, check the following:

- Verify router interface IP addresses.
- Confirm that both router interfaces are enabled using `no shutdown`.
- Check that router interfaces show `up/up`.
- Verify each PC's IP address and subnet mask.
- Confirm that the default gateway is correct.
- Check the DHCP pool configuration.
- Verify DHCP bindings using `show ip dhcp binding`.
- Ensure PCs in LAN 2 are configured to obtain IP addresses through DHCP.

## Key Networking Concepts

- **Static IP Addressing:** IP addresses are manually configured on network devices.
- **DHCP:** Automatically assigns IP addresses and other network settings to clients.
- **DHCP Excluded Address:** Prevents specified IP addresses from being assigned by DHCP.
- **Default Gateway:** Allows devices to communicate with destinations outside their local subnet.
- **Inter-Network Routing:** Enables communication between different IP networks through a router.

## Lab Outcome

Successfully configured two separate LAN networks using static IP addressing and DHCP.

- LAN 1 uses static IP configuration.
- LAN 2 receives IP addresses through DHCP.
- DHCP assigns `192.168.2.11`, `192.168.2.12`, and `192.168.2.13`.
- Both LAN networks communicate through the Cisco 1941 router.
- Inter-network connectivity is verified using ICMP ping.

## Project Files

| File | Description |
|---|---|
| `Lab-03.pkt` | Cisco Packet Tracer project |
| `topology.png` | Network topology |
| `static-ip.png` | Static IP configuration |
| `dhcp.png` | DHCP configuration |
| `connectivity-test.png` | Connectivity verification |

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 1941 Router
- Cisco 2960 Switches
- IPv4 Addressing
- DHCP
- ICMP / Ping

## Learning Path

CCNA 200-301 – Networking Fundamentals and IP Connectivity

---

**Author:** Arsalan Younis  
**GitHub:** [Arslan-07](https://github.com/Arslan-07)  
**Repository:** [Packet-Tracer-Lab](https://github.com/Arslan-07/Packet-Tracer-Lab)
