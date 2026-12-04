# Lab 06 – Basic Cisco Router Configuration

**CCNA Practical Networking Lab | Cisco Packet Tracer**

## Overview

This lab focuses on basic Cisco IOS router configuration using Cisco Packet Tracer.

The practical covers essential router administration tasks, including hostname configuration, privileged EXEC password, console password, MOTD banner, and IPv4 interface configuration.

The router interface was enabled, and connectivity was verified between the router and connected PCs using the `ping` command.

## Objectives

- Understand basic Cisco IOS configuration modes.
- Configure a router hostname.
- Configure an enable secret password.
- Configure console access password.
- Configure a Message of the Day (MOTD) banner.
- Assign an IPv4 address to a router interface.
- Enable the router interface using `no shutdown`.
- Configure static IP addresses on PCs.
- Verify interface status using Cisco IOS commands.
- Test network connectivity using ICMP ping.
- Save router configuration to startup configuration.

## Network Topology

The topology consists of one Cisco 1941 router connected to a Cisco 2960 switch, with two PCs connected to the switch.

### Devices Used

- 1 × Cisco 1941 Router (R1)
- 1 × Cisco 2960 Switch (SW1)
- 2 × PCs (PC0 and PC1)
- Copper Straight-Through Cables

### Topology Diagram

![Lab 06 Network Topology](topology.png)

## IP Addressing Scheme

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| R1 | GigabitEthernet0/0 | 192.168.10.1 | 255.255.255.0 |
| PC0 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.10.11 | 255.255.255.0 |

**Default Gateway for both PCs:** `192.168.10.1`

## Router Configuration

The Cisco 1941 router was configured using Cisco IOS CLI.

### 1. Enter Privileged EXEC Mode

```cisco
enable
```

### 2. Enter Global Configuration Mode and Configure Hostname

```cisco
configure terminal
hostname R1
```

### 3. Configure Enable Secret Password

```cisco
enable secret CCNA123
```

The `enable secret` command configures an encrypted privileged EXEC password in the router configuration.

### 4. Configure Console Password

```cisco
line console 0
password CCNA123
login
exit
```

The `login` command enables password authentication on the console line.

### 5. Configure MOTD Banner

```cisco
banner motd #Unauthorized Access Prohibited!#
```

The MOTD banner displays a warning message when someone accesses the device.

### 6. Configure Router Interface

```cisco
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

The router interface was assigned the IP address `192.168.10.1/24` and enabled using `no shutdown`.

### 7. Save Router Configuration

```cisco
end
copy running-config startup-config
```

This command saves the current running configuration to the startup configuration so it can be retained after a restart.

## Router Configuration Evidence

### Router Configuration – Part 1

![Router Configuration Part 1](router-configuration-1.png)

### Router Configuration – Part 2

![Router Configuration Part 2](router-configuration-2.png)

## Interface Verification

The following command was used to verify the router interface status:

```cisco
show ip interface brief
```

![Interface Verification](interface-verification.png)

**Result:** GigabitEthernet0/0 was successfully configured with IP address `192.168.10.1` and interface status `up/up`.

## Connectivity Testing

Connectivity was tested using ICMP ping commands.

### Test 1: PC0 to Router R1

```bash
ping 192.168.10.1
```

Result: Successful connectivity.

### Test 2: PC0 to PC1

```bash
ping 192.168.10.11
```

Result: Successful connectivity.

### Ping Verification

![Ping Verification](ping-verification.png)

**Test Results:**

- Router connectivity: Successful
- PC-to-PC connectivity: Successful
- Packets Sent: 4
- Packets Received: 4
- Packet Loss: 0%

## Important Cisco IOS Commands Practiced

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `hostname R1` | Configure router hostname |
| `enable secret` | Configure privileged EXEC password |
| `line console 0` | Enter console line configuration |
| `password` | Configure console password |
| `login` | Enable console password authentication |
| `banner motd` | Configure login warning banner |
| `interface g0/0` | Enter interface configuration mode |
| `ip address` | Assign IPv4 address |
| `no shutdown` | Enable router interface |
| `show ip interface brief` | Verify interface status |
| `show running-config` | Display current running configuration |
| `copy running-config startup-config` | Save configuration |

## Key Learning Outcomes

Through this practical lab, I learned:

- Basic Cisco IOS router configuration.
- Different Cisco IOS configuration modes.
- Router hostname and password configuration.
- Console access configuration.
- MOTD banner configuration.
- Router interface IPv4 addressing.
- Enabling router interfaces.
- Verifying interface status.
- Saving router configuration.
- Testing network connectivity using ICMP ping.

## Tools and Technologies Used

- Cisco Packet Tracer
- Cisco 1941 Router
- Cisco 2960 Switch
- Two PCs
- Cisco IOS CLI

## Lab Files

| File | Description |
|---|---|
| `Lab-06.pkt` | Complete Packet Tracer project |
| `topology.png` | Network topology |
| `router-configuration-1.png` | Router configuration screenshot, Part 1 |
| `router-configuration-2.png` | Router configuration screenshot, Part 2 |
| `interface-verification.png` | Router interface verification |
| `ping-verification.png` | Connectivity test results |

## Author

**Arslan Younis**

GitHub: [Arslan-07](https://github.com/Arslan-07)

Repository: [Packet-Tracer-Lab](https://github.com/Arslan-07/Packet-Tracer-Lab)
