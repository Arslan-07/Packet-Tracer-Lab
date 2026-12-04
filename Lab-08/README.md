# Lab 08 – Static Routing Between Two Networks

## Overview

In this lab, I connected two Cisco 1941 routers using a Serial DCE/DTE connection and configured two separate LAN networks.

I configured static routes on both routers to enable communication between PCs located on different networks through Cisco Packet Tracer.

## Objectives

- Connect two routers using a Serial DCE/DTE link.
- Configure router interfaces with IPv4 addresses.
- Understand `/24` and `/30` subnet masks.
- Configure static routes on both routers.
- Understand next-hop IP addresses.
- Verify connected and static routes in routing tables.
- Test router-to-router connectivity.
- Verify end-to-end communication between PCs.

## Devices and Tools Used

- 2 × Cisco 1941 Routers (R1 and R2)
- 2 × PCs (PC0 and PC1)
- 1 × Serial DCE/DTE cable
- Ethernet cables
- Cisco Packet Tracer

## Network Topology

Two separate LANs are connected through two Cisco routers using a point-to-point Serial connection.

![Network Topology](topology.png)

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | FastEthernet0 | 192.168.1.2 | 255.255.255.0 |
| R1 | GigabitEthernet0/0 | 192.168.1.1 | 255.255.255.0 |
| R1 | Serial0/1/0 | 10.0.0.1 | 255.255.255.252 |
| R2 | Serial0/1/0 | 10.0.0.2 | 255.255.255.252 |
| R2 | GigabitEthernet0/0 | 192.168.2.1 | 255.255.255.0 |
| PC1 | FastEthernet0 | 192.168.2.2 | 255.255.255.0 |

### Network Details

| Network | Network Address | Purpose |
|---|---|---|
| LAN 1 | 192.168.1.0/24 | PC0 and R1 |
| Serial Link | 10.0.0.0/30 | Connection between R1 and R2 |
| LAN 2 | 192.168.2.0/24 | PC1 and R2 |

The `/30` subnet provides two usable host addresses, which are assigned to the two router serial interfaces.

## Default Gateway Configuration

| PC | IP Address | Default Gateway |
|---|---|---|
| PC0 | 192.168.1.2 | 192.168.1.1 |
| PC1 | 192.168.2.2 | 192.168.2.1 |

Each PC uses its local router interface as its default gateway to reach remote networks.

## Router Configuration

### Router R1

```cisco
enable
configure terminal

hostname R1

interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit

interface serial 0/1/0
 ip address 10.0.0.1 255.255.255.252
 no shutdown
 exit

ip route 192.168.2.0 255.255.255.0 10.0.0.2

end
```

### Router R2

```cisco
enable
configure terminal

hostname R2

interface gigabitEthernet 0/0
 ip address 192.168.2.1 255.255.255.0
 no shutdown
 exit

interface serial 0/1/0
 ip address 10.0.0.2 255.255.255.252
 no shutdown
 exit

ip route 192.168.1.0 255.255.255.0 10.0.0.1

end
```

**Important:** The Serial DCE interface requires a clock rate for synchronization. A clock rate of `64000` was configured on the DCE end where required. The DTE end does not need a clock rate command.

## Static Routing Configuration

Static routes were configured manually on both routers so they could reach the remote LAN.

**R1 – Route to LAN 2**

```cisco
ip route 192.168.2.0 255.255.255.0 10.0.0.2
```

R1 forwards traffic for `192.168.2.0/24` to R2 through next-hop address `10.0.0.2`.

**R2 – Route to LAN 1**

```cisco
ip route 192.168.1.0 255.255.255.0 10.0.0.1
```

R2 forwards traffic for `192.168.1.0/24` to R1 through next-hop address `10.0.0.1`.

### How Static Routing Works

- R1 knows its directly connected LAN and Serial network.
- R2 knows its directly connected LAN and Serial network.
- Static routes tell each router how to reach the remote LAN.
- Both routers need a route to the opposite LAN for two-way communication.

## Verification Commands

The following Cisco IOS commands were used to verify router configuration and connectivity.

```cisco
show ip interface brief
show ip route
show running-config
```

| Command | Purpose |
|---|---|
| `show ip interface brief` | Checks interface status and IP addresses |
| `show ip route` | Displays the routing table |
| `show running-config` | Displays the active router configuration |

## Router-to-Router Connectivity Testing

The Serial connection was tested using ping commands.

**R1 to R2**

```cisco
ping 10.0.0.2
```

![R1 to R2 Connectivity](R1-to-R2-connectivity.png)

**R2 to R1**

```cisco
ping 10.0.0.1
```

![R2 to R1 Connectivity](R2-to-R1-connectivity.png)

**Result:** Successful communication was verified between both routers over the Serial link.

## Routing Table Verification

The routing tables were checked on both routers using:

```cisco
show ip route
```

### R1 Routing Table

![R1 Routing Table](R1%20routing-table.png)

### R2 Routing Table

![R2 Routing Table](R2%20routing-table.png)

### Understanding Routing Table Codes

| Code | Meaning |
|---|---|
| C | Directly Connected Route |
| L | Local Route |
| S | Static Route |

The `C` routes represent networks directly connected to a router. The `S` routes represent networks manually added using static routing.

## PC IP Configuration

### PC0 Configuration

![PC0 IP Configuration](PC0-IP%20configuration.png)

- IP Address: `192.168.1.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.1.1`

### PC1 Configuration

![PC1 IP Configuration](PC1-IP%20configuration.png)

- IP Address: `192.168.2.2`
- Subnet Mask: `255.255.255.0`
- Default Gateway: `192.168.2.1`

## End-to-End Connectivity Testing

Communication between the two PCs was tested to verify that static routing was working correctly.

**PC0 to PC1**

```text
ping 192.168.2.2
```

**PC1 to PC0**

```text
ping 192.168.1.2
```

![End-to-End Connectivity Test](connectivity-test.png)

**Result:** Both PCs successfully communicated with each other with 0% packet loss, as recorded in the lab results.

## Packet Flow Explanation

When PC0 sends data to PC1:

1. PC0 identifies that the destination is outside its local network.
2. PC0 forwards the packet to its default gateway, R1 (`192.168.1.1`).
3. R1 checks its routing table and finds a static route to `192.168.2.0/24`.
4. R1 forwards the packet to R2 through the Serial link.
5. R2 receives the packet and forwards it to PC1 through its LAN interface.
6. PC1 receives the packet.

The reverse communication uses the static route configured on R2.

## Key Learnings

- Router-to-router Serial connectivity.
- Serial DCE/DTE connection.
- IPv4 addressing and subnetting.
- Difference between `/24` and `/30` subnet masks.
- Default gateway configuration.
- Static routing and next-hop addresses.
- Directly connected and static routes.
- Routing table verification.
- Router-to-router and end-to-end connectivity testing.
- Basic network troubleshooting.

## Lab Results

- Successfully connected two Cisco 1941 routers.
- Configured two separate LAN networks.
- Established a Serial connection between R1 and R2.
- Configured static routes on both routers.
- Verified router interfaces and routing tables.
- Successfully tested router-to-router communication.
- Verified communication between PC0 and PC1.

## Lab Status

**Completed Successfully**

Both routers were configured with static routes, and connectivity was verified between the routers and end devices.

## Lab Files

- `Lab-08.pkt` – Packet Tracer project file.
- `topology.png` – Network topology.
- `PC0-IP configuration.png` – PC0 IP settings.
- `PC1-IP configuration.png` – PC1 IP settings.
- `R1 Config.png` – R1 configuration.
- `R2 Config.png` – R2 configuration.
- `R1 routing-table.png` – R1 routing table.
- `R2 routing-table.png` – R2 routing table.
- `R1-to-R2-connectivity.png` – R1 to R2 ping test.
- `R2-to-R1-connectivity.png` – R2 to R1 ping test.
- `connectivity-test.png` – End-to-end connectivity test.

## Author

**Arsalan Younis**

GitHub: [Arslan-07](https://github.com/Arslan-07)
