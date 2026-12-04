# Lab 04 – IPv4 Addressing, Subnet Mask and Basic Troubleshooting

## Overview

This lab focuses on IPv4 addressing, subnet masks, Network ID, Host ID, and basic network connectivity troubleshooting using Cisco Packet Tracer.

The practical demonstrates communication between devices within the same network and explains why communication between different IP networks requires a Layer 3 routing device.

## Objectives

- Understand IPv4 addressing and subnet masks.
- Identify Network ID and Host ID.
- Understand `/24` CIDR notation.
- Calculate the network address, usable host range, and broadcast address.
- Configure static IP addresses on PCs.
- Verify connectivity between devices using the `ping` command.
- Understand why communication between different networks requires routing.
- Perform basic network troubleshooting.

## Network Topology

The topology consists of three PCs connected to a Cisco 2960 switch using Copper Straight-Through cables.

- PC0
- PC1
- PC2
- Cisco 2960 Switch

All three PCs are configured within the same IPv4 network.

![Network Topology](topology.png)

## IP Addressing Table

| Device | IP Address | Subnet Mask | Network ID |
|---|---|---|---|
| PC0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.0 |
| PC1 | 192.168.10.20 | 255.255.255.0 | 192.168.10.0 |
| PC2 | 192.168.10.30 | 255.255.255.0 | 192.168.10.0 |

**Default Gateway:** Not required for communication between these PCs because they are in the same subnet.

## IP Configuration

### PC0 Configuration

- IP Address: `192.168.10.10`
- Subnet Mask: `255.255.255.0`

![PC0 IP Configuration](pc0-ip.png)

### PC1 Configuration

- IP Address: `192.168.10.20`
- Subnet Mask: `255.255.255.0`

![PC1 IP Configuration](pc1-ip.png)

### PC2 Configuration

- IP Address: `192.168.10.30`
- Subnet Mask: `255.255.255.0`

![PC2 IP Configuration](pc2-ip.png)

## Understanding the /24 Subnet Mask

The subnet mask `255.255.255.0` is represented as `/24` in CIDR notation.

It means:

- First 24 bits represent the network portion.
- Remaining 8 bits represent the host portion.

For the network `192.168.10.0/24`:

| Network Detail | Value |
|---|---|
| Network Address | 192.168.10.0 |
| First Usable IP | 192.168.10.1 |
| Last Usable IP | 192.168.10.254 |
| Broadcast Address | 192.168.10.255 |
| Total IP Addresses | 256 |
| Usable Host Addresses | 254 |

## Connectivity Testing

The `ping` command was used to verify communication between all three PCs.

### Test 1: PC0 to PC1

```bash
ping 192.168.10.20
```

Result: Successful connectivity.

### Test 2: PC0 to PC2

```bash
ping 192.168.10.30
```

Result: Successful connectivity.

### Test 3: PC1 to PC2

```bash
ping 192.168.10.30
```

Result: Successful connectivity.

### Ping Verification

![Ping Verification](ping-verification.png)

All three PCs successfully communicated within the same network.

| Test | Packets Sent | Received | Lost |
|---|---:|---:|---:|
| PC0 → PC1 | 4 | 4 | 0 |
| PC0 → PC2 | 4 | 4 | 0 |
| PC1 → PC2 | 4 | 4 | 0 |

⚠ Note PC1 to PC2 Ping SS Not added

## Different Subnet Troubleshooting

To understand communication between different IP networks, PC2 was temporarily assigned an IP address from another subnet.

### Temporary PC2 Configuration

- IP Address: `192.168.11.30`
- Subnet Mask: `255.255.255.0`

![Different Subnet IP Configuration](different-subnet-ip.png)

### Connectivity Test

From PC0, the following command was executed:

```bash
ping 192.168.11.30
```

**Result:** Request timed out.

- Packets Sent: 4
- Packets Received: 0
- Packets Lost: 4
- Packet Loss: 100%

![Different Subnet Ping Test](different-subnet-test.png)

### Why Did the Ping Fail?

PC0 belongs to network `192.168.10.0/24`, while PC2 was temporarily configured in network `192.168.11.0/24`.

These are two different IP networks.

A Layer 2 switch forwards Ethernet frames within its VLAN but does not perform routing between different IP networks.

Since no router or Layer 3 routing was configured, PC0 could not reach PC2 through the different subnet.

**Important:** Communication between different IP networks requires a router or Layer 3 switch with appropriate routing configuration.

### Restoring the Original Configuration

After the troubleshooting test, PC2 was restored to its original configuration:

- IP Address: `192.168.10.30`
- Subnet Mask: `255.255.255.0`

Connectivity was tested again and successful communication was restored.

## Key Concepts Learned

- IPv4 Addressing
- Subnet Mask (`255.255.255.0`)
- CIDR Notation (`/24`)
- Network ID and Host ID
- Network Address and Broadcast Address
- Usable Host Range
- Same-Subnet Communication
- Different-Subnet Communication
- Layer 2 Switching vs Layer 3 Routing
- Basic Connectivity Troubleshooting
- ICMP and Ping Verification

## Tools and Devices Used

- Cisco Packet Tracer
- Cisco 2960 Switch
- Three PCs
- Copper Straight-Through Cables

## Lab Files

| File | Description |
|---|---|
| `Lab-04.pkt` | Complete Packet Tracer project |
| `topology.png` | Network topology |
| `pc0-ip.png` | PC0 IP configuration |
| `pc1-ip.png` | PC1 IP configuration |
| `pc2-ip.png` | PC2 IP configuration |
| `ping-verification.png` | Successful connectivity tests |
| `different-subnet-ip.png` | Temporary different-subnet configuration |
| `different-subnet-test.png` | Failed ping troubleshooting evidence |

## Lab Status

**Successfully Completed**

## Author

**Arsalan Younis**

- GitHub: [Arslan-07](https://github.com/Arslan-07)
- Repository: [Packet-Tracer-Lab](https://github.com/Arslan-07/Packet-Tracer-Lab)
