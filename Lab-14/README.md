# Lab 14 — CIDR and Route Summarization

![Cisco Packet Tracer](https://img.shields.io/badge/Platform-Cisco%20Packet%20Tracer%209.0-blue)
![Networking](https://img.shields.io/badge/Domain-Computer%20Networking-orange)
![Topic](https://img.shields.io/badge/Topic-CIDR%20%26%20Route%20Summarization-green)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Lab Overview

This lab demonstrates **Classless Inter-Domain Routing (CIDR)** and **Route Summarization** using Cisco Packet Tracer 9.0.

The objective is to understand how CIDR notation represents network prefixes and how multiple smaller network routes can be combined into a single summarized route.

The lab uses multiple routers and end devices to explore routing behavior, routing table entries, and end-to-end connectivity.

Through this practical implementation, I explored how route summarization helps simplify routing tables and improve network scalability.

## 2. Lab Objectives

The main objectives of this lab are:

- Understand Classless Inter-Domain Routing (CIDR).
- Understand IPv4 prefix lengths and subnet masks.
- Identify network addresses using CIDR notation.
- Understand the concept of route summarization.
- Learn how multiple network routes can be represented by a summarized prefix.
- Configure routers for network communication.
- Analyze routing tables across multiple routers.
- Verify network connectivity using ICMP ping.
- Understand the benefits of route summarization.

## 3. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Cisco Packet Tracer 9.0 | Network simulation |
| Cisco Routers | Routing and network communication |
| IPv4 Addressing | Network addressing |
| CIDR | Classless IP addressing |
| Static Routing | Manual route configuration |
| Route Summarization | Combining multiple routes |
| ICMP | Connectivity testing |

## 4. Network Topology

The network topology was designed and implemented in Cisco Packet Tracer using multiple routers and PCs.

The topology provides a practical environment for studying routing behavior, route summarization, and communication between different networks.

### Network Topology Diagram

![Lab 14 Network Topology](network-topology.png)

## 5. Concepts Covered

### 5.1 Classless Inter-Domain Routing (CIDR)

CIDR is an IP addressing method that uses prefix notation to identify the network portion of an IP address.

Unlike traditional classful addressing, CIDR allows flexible network allocation using different prefix lengths.

**Example:**

| Parameter | Value |
|---|---|
| IP Address | `192.168.1.10` |
| Subnet Mask | `255.255.255.0` |
| CIDR Prefix | `/24` |
| Network Address | `192.168.1.0` |

In this example, `/24` indicates that the first 24 bits represent the network portion, while the remaining 8 bits represent the host portion.

### 5.2 Route Summarization

Route Summarization is the process of combining multiple contiguous network routes into a single summarized route.

Instead of maintaining separate routing entries for every individual network, a router can use one summary route to represent multiple networks when their address ranges allow it.

**Example:**

Multiple networks may be represented by a single summary prefix if they meet the requirements for summarization.

The summary must:

- Cover all intended networks.
- Use the correct prefix length.
- Follow binary network-boundary alignment.
- Avoid including unintended networks where unnecessary.

### Benefits of Route Summarization

- Reduces routing table entries.
- Simplifies network management.
- Improves routing scalability.
- Can reduce routing update overhead in routing protocols that advertise summaries.
- Makes large network designs easier to manage.

## 6. Lab Implementation

The lab was implemented in Cisco Packet Tracer using multiple routers and end devices.

The implementation included the following activities:

1. Designed the network topology.
2. Connected routers and end devices.
3. Configured router interfaces.
4. Assigned IPv4 addresses to network interfaces and PCs.
5. Configured routing between different networks.
6. Implemented route summarization.
7. Inspected routing tables on R1, R2, and R3.
8. Tested connectivity between end devices and routers.

## 7. Routing Table Verification

Routing tables were inspected on all three routers to understand how network routes were learned or configured.

The following Cisco IOS command was used:

```cisco
show ip route
```

### R1 Routing Table

![R1 Routing Table](R1-Routing-Table.png)

### R2 Routing Table

![R2 Routing Table](R2-Routing-Table.png)

### R3 Routing Table

![R3 Routing Table](R3-Routing-Table.png)

Routing table analysis helps identify:

- Directly connected networks.
- Local interface routes.
- Static routes.
- Route prefixes and subnet masks.
- Summarized routes, where configured.

## 8. Connectivity Verification

Connectivity was tested using the `ping` command to verify communication between different network segments.

### 8.1 PC0 Connectivity Tests

The following screenshots document connectivity testing from PC0.

**Ping Verification**

![PC0 Ping Verification](PC0-Ping-Verification.png)

**Additional Ping Test 1**

![PC0 Ping Verification 1](PC0-Ping-Verification-1.png)

**Additional Ping Test 2**

![PC0 Ping Verification 2](PC0-Ping-Verification-2.png)

### 8.2 PC5 Connectivity Tests

The following screenshots document connectivity testing from PC5.

**Ping Verification**

![PC5 Ping Verification](PC5-Ping-Verification.png)

**Additional Ping Test 1**

![PC5 Ping Verification 1](PC5-Ping-Verification-1.png)

**Additional Ping Test 2**

![PC5 Ping Verification 2](PC5-Ping-Verification-2.png)

### 8.3 Router-to-Router Connectivity

Router-to-router connectivity was also tested to verify communication between routing devices.

![Router Ping Verification](Router-Ping-Verification.png)

## 9. Handwritten Notes

The following handwritten notes contain supporting theoretical concepts and calculations related to CIDR and route summarization.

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

## 10. Verification Commands

The following Cisco IOS commands are useful for inspecting router interfaces and routing information.

### Routing Table

```cisco
show ip route
```

### Interface Status

```cisco
show ip interface brief
```

### Connectivity Testing

```cmd
ping <destination-ip>
```

These commands help verify interface status, routing information, and end-to-end network connectivity.

## 11. Skills Learned

Through this lab, I gained practical experience in:

- Understanding CIDR notation and prefix lengths.
- Working with IPv4 network addresses and subnet masks.
- Understanding route summarization.
- Understanding how multiple routes can be represented by a summary prefix.
- Configuring routers for network communication.
- Understanding static routing.
- Reading and analyzing Cisco routing tables.
- Verifying connectivity using ICMP ping.
- Identifying and troubleshooting routing issues.
- Documenting network configurations and test results.

## 12. Project Files

| File Name | Description |
|---|---|
| `Lab-14-CIDR & Route Summarization.pkt` | Complete Cisco Packet Tracer project |
| `network-topology.png` | Network topology diagram |
| `R1-Routing-Table.png` | R1 routing table |
| `R2-Routing-Table.png` | R2 routing table |
| `R3-Routing-Table.png` | R3 routing table |
| `PC0-Ping-Verification.png` | PC0 connectivity test |
| `PC0-Ping-Verification-1.png` | PC0 additional ping test |
| `PC0-Ping-Verification-2.png` | PC0 additional ping test |
| `PC5-Ping-Verification.png` | PC5 connectivity test |
| `PC5-Ping-Verification-1.png` | PC5 additional ping test |
| `PC5-Ping-Verification-2.png` | PC5 additional ping test |
| `Router-Ping-Verification.png` | Router-to-router connectivity test |
| `Notes-1.png` to `Notes-5.png` | Handwritten theoretical notes |

## 13. Lab Conclusion

Successfully completed Lab 14: CIDR and Route Summarization using Cisco Packet Tracer 9.0.

This lab provided practical exposure to classless IPv4 addressing, route summarization concepts, router configuration, routing table analysis, and network connectivity verification.

It strengthened my understanding of how routing information can be organized and how route summarization can simplify routing in larger network environments.

**Lab Status:** Completed Successfully.

**Learning Approach:** Learn → Configure → Verify → Troubleshoot → Document.
