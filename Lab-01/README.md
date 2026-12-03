# Lab 01: Direct PC-to-PC Connectivity

## 1. Overview

This lab demonstrates how two computers communicate directly over an Ethernet connection without using an intermediate network device such as a switch or router.

The purpose is to understand basic LAN communication, IPv4 addressing, subnet masks, and connectivity verification using the `ping` command.

## 2. Learning Objectives

- Understand basic LAN communication.
- Establish a direct PC-to-PC network connection.
- Configure static IPv4 addresses.
- Understand subnet masks.
- Verify connectivity using the ping command.
- Identify basic network connectivity issues.

## 3. Network Topology

**Network Devices:**
- 2 PCs (PC0 and PC1)
- 1 Direct Ethernet connection
- No switch
- No router

![Network Topology](lab-01-topology.png)

## 4. IP Addressing Scheme

| Device | IPv4 Address | Subnet Mask |
|---|---|---|
| PC0 | 192.168.1.1 | 255.255.255.0 |
| PC1 | 192.168.1.2 | 255.255.255.0 |

**Network Information:**

- Network Address: `192.168.1.0/24`
- Subnet Mask: `255.255.255.0`
- Default Gateway: Not required for communication within the same subnet.

## 5. Configuration Procedure

1. Open Cisco Packet Tracer.
2. Add two PC devices to the workspace.
3. Connect both PCs directly using an appropriate Ethernet cable.
4. Open PC0 and navigate to Desktop → IP Configuration.
5. Assign IP address `192.168.1.1`.
6. Set subnet mask to `255.255.255.0`.
7. Open PC1 and configure IP address `192.168.1.2`.
8. Set its subnet mask to `255.255.255.0`.
9. Wait for the Ethernet connection to become active.

### PC0 IP Configuration

![PC0 IP Configuration](lab-01%20PC0-ip-configuration.png)

### PC1 IP Configuration

![PC1 IP Configuration](lab-01%20PC1-ip-configuration.png)

## 6. Connectivity Verification

Open PC0 → Desktop → Command Prompt.

Execute the following command:

```bash
ping 192.168.1.2
```

**Expected Result:** Successful ICMP replies from PC1.

![Ping Verification](lab-01-ping-verification.png)

## 7. Technical Concepts Learned

- Local Area Network (LAN)
- Direct PC-to-PC communication
- Ethernet connectivity
- IPv4 addressing
- Subnet masks
- Network address identification
- ICMP and ping
- Basic network troubleshooting

## 8. Troubleshooting

If connectivity fails, check the following:

1. Verify the Ethernet cable connection.
2. Check the network interface status.
3. Verify both IP addresses.
4. Confirm the subnet masks.
5. Ensure both PCs belong to the same subnet.

## 9. Lab Outcome

Established direct communication between PC0 and PC1 using static IPv4 addressing and verified network connectivity using the ping command.

## 10. Project Files

**Cisco Packet Tracer Project:** `packetTracer-Lab-01.pkt`

**Tool:** Cisco Packet Tracer  
**Learning Path:** CCNA Networking Fundamentals  
**Author:** Arsalan Younis
