
# Lab 14: CIDR & Route Summarization

## 📌 Lab Overview
This lab focuses on Classless Inter-Domain Routing (CIDR) and Route Summarization. It demonstrates how network prefixes are used and how multiple network routes can be combined into a single summarized route to simplify routing tables.

The lab was designed and implemented using Cisco Packet Tracer 9.0.

## 🎯 Lab Objectives
- Understand CIDR notation and prefix lengths.
- Identify network addresses using CIDR.
- Understand route summarization.
- Configure routers for network communication.
- Analyze routing tables on multiple routers.
- Verify connectivity using ping commands.
- Understand the benefits of route summarization.

## 🛠️ Tools & Technologies
- Cisco Packet Tracer 9.0
- Cisco Routers
- IPv4 Addressing
- CIDR
- Static Routing
- Route Summarization
- ICMP Ping

## 🌐 Network Topology

![Network Topology](network-topology.png)

## 📚 Concepts Covered

### 1. CIDR (Classless Inter-Domain Routing)
CIDR is a method of IP addressing that uses prefix notation to identify network and host portions of an IP address.

**Example:**
- IP Address: `192.168.1.10`
- Subnet Mask: `255.255.255.0`
- CIDR Prefix: `/24`

### 2. Route Summarization
Route Summarization combines multiple smaller network routes into a single summarized route.

**Benefits:**
- Reduces routing table entries.
- Simplifies network management.
- Improves routing efficiency.
- Reduces routing update overhead.

## ⚙️ Lab Implementation
The lab was implemented in Cisco Packet Tracer using multiple routers and PCs.

Implementation activities:
- Created the network topology.
- Configured router interfaces.
- Assigned IP addresses.
- Configured routing.
- Implemented route summarization.
- Verified routing tables.
- Tested end-to-end connectivity.

## 📋 Routing Table Verification

Routing tables were verified using:

```bash
show ip route
```

### R1 Routing Table
![R1 Routing Table](R1-Routing-Table.png)

### R2 Routing Table
![R2 Routing Table](R2-Routing-Table.png)

### R3 Routing Table
![R3 Routing Table](R3-Routing-Table.png)

## 📡 Connectivity Verification

### PC0 Ping Verification

![PC0 Ping Verification](PC0-Ping-Verification.png)

![PC0 Ping Verification 1](PC0-Ping-Verification-1.png)

![PC0 Ping Verification 2](PC0-Ping-Verification-2.png)

### PC5 Ping Verification

![PC5 Ping Verification](PC5-Ping-Verification.png)

![PC5 Ping Verification 1](PC5-Ping-Verification-1.png)

![PC5 Ping Verification 2](PC5-Ping-Verification-2.png)

### Router-to-Router Ping Verification

![Router Ping Verification](Router-Ping-Verification.png)

## 📝 Handwritten Notes

### Notes 1
![Notes 1](Notes-1.png)

### Notes 2
![Notes 2](Notes-2.png)

### Notes 3
![Notes 3](Notes-3.png)

### Notes 4
![Notes 4](Notes-4.png)

### Notes 5
![Notes 5](Notes-5.png)

## 📁 Project Files

| File Name | Description |
|---|---|
| `Lab-14-CIDR & Route Summarization.pkt` | Complete Packet Tracer project |
| `network-topology.png` | Network topology diagram |
| `Notes-1.png` | Handwritten notes – 1 |
| `Notes-2.png` | Handwritten notes – 2 |
| `Notes-3.png` | Handwritten notes – 3 |
| `Notes-4.png` | Handwritten notes – 4 |
| `Notes-5.png` | Handwritten notes – 5 |
| `PC0-Ping-Verification.png` | PC0 ping test |
| `PC0-Ping-Verification-1.png` | PC0 ping test – 1 |
| `PC0-Ping-Verification-2.png` | PC0 ping test – 2 |
| `PC5-Ping-Verification.png` | PC5 ping test |
| `PC5-Ping-Verification-1.png` | PC5 ping test – 1 |
| `PC5-Ping-Verification-2.png` | PC5 ping test – 2 |
| `Router-Ping-Verification.png` | Router connectivity verification |
| `R1-Routing-Table.png` | R1 routing table |
| `R2-Routing-Table.png` | R2 routing table |
| `R3-Routing-Table.png` | R3 routing table |

## ✅ Conclusion

Successfully completed Lab 14: CIDR & Route Summarization using Cisco Packet Tracer.

