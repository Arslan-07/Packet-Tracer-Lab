# Lab 09 – IPv4 Address Classes and Private/Public IP Addresses

## Overview

In this lab, I practiced identifying IPv4 address classes, default subnet masks, and private and special-purpose IPv4 addresses using Cisco Packet Tracer.

I created a basic LAN topology consisting of four PCs connected to a Cisco 2960 switch. Each PC was assigned a different IPv4 address to study address classes and identify the type of address.

## Objectives

- Understand the 32-bit structure of IPv4 addresses.
- Identify historical IPv4 Classes A, B, C, D, and E.
- Understand classful default subnet masks.
- Identify the private IPv4 address ranges.
- Distinguish private addresses from public and special-purpose addresses.
- Verify IP configurations using the `ipconfig` command.

## Network Topology

The network consists of:

- 4 PCs
- 1 Cisco 2960 switch
- Copper Straight-Through cables

![Network Topology](topology.png)

## IPv4 Addressing Configuration

The following IPv4 addresses and subnet masks were configured:

| Device | IPv4 Address | Subnet Mask | Historical Class | Address Type |
|---|---|---|---|---|
| PC0 | `10.0.0.1` | `255.0.0.0` (`/8`) | A | Private |
| PC1 | `172.16.0.1` | `255.255.0.0` (`/16`) | B | Private |
| PC2 | `192.168.1.1` | `255.255.255.0` (`/24`) | C | Private |
| PC3 | `192.0.0.1` | `255.255.255.0` (`/24`) | C | Special-purpose |

## IPv4 Address Classes

Historically, IPv4 addresses were divided into five classes based on their first octet.

| Class | First Octet Range | Historical Default Mask | Purpose |
|---|---:|---|---|
| A | 1–126 | `255.0.0.0` (`/8`) | Unicast |
| B | 128–191 | `255.255.0.0` (`/16`) | Unicast |
| C | 192–223 | `255.255.255.0` (`/24`) | Unicast |
| D | 224–239 | Not applicable | Multicast |
| E | 240–255 | Not applicable | Reserved/experimental |

**Important:** Classful addressing is a historical addressing system. Modern IPv4 networks generally use CIDR (Classless Inter-Domain Routing), which allows flexible subnet sizes.

## Private IPv4 Address Ranges

Private IPv4 addresses are used inside private networks and are not directly routable across the public internet.

The three private IPv4 ranges defined by RFC 1918 are:

| Private Range | CIDR | Historical Class |
|---|---|---|
| `10.0.0.0 – 10.255.255.255` | `10.0.0.0/8` | A |
| `172.16.0.0 – 172.31.255.255` | `172.16.0.0/12` | B |
| `192.168.0.0 – 192.168.255.255` | `192.168.0.0/16` | C |

The addresses assigned to PC0, PC1, and PC2 belong to these private ranges.

## Private, Public, and Special-Purpose Addresses

- **Private IP:** Used within private networks, such as `192.168.1.1`.
- **Public IP:** A globally routable address assigned for communication over the public internet.
- **Special-purpose IP:** Reserved for specific technical functions and not necessarily usable as an ordinary public or private host address.

In this lab, PC3 uses `192.0.0.1`, which belongs to the special-purpose `192.0.0.0/24` address block. It should not be classified as an RFC 1918 private address or an ordinary public IP.

**Note:** This lab demonstrates address identification. It does not include a practical public-IP configuration or internet connectivity test.

## IP Configuration Verification

I used the following command on each PC to verify its IPv4 configuration:

```text
ipconfig
```

The command displays the configured IP address, subnet mask, and other available network information.

## Practical Screenshots

### PC0 – IP Configuration

![PC0 IP Configuration](pc0-ip-configuration.png)

### PC1 – IP Configuration

![PC1 IP Configuration](pc1-ip-configuration.png)

### PC2 – IP Configuration

![PC2 IP Configuration](pc2-ip-configuration.png)

### PC3 – IP Configuration

![PC3 IP Configuration](pc3-ip-configuration.png)

### IPv4 Address Identification

![IP Identification](ip-identification.png)

## Important Networking Concepts

- IPv4 addresses are 32 bits long.
- The first octet helps identify the historical address class.
- Historical Classes A, B, and C have different default subnet masks.
- Private IPv4 addresses are defined by three RFC 1918 ranges.
- Not every non-private IP address is an ordinary public IP; some address blocks are reserved for special purposes.
- CIDR is used in modern IPv4 network design.

## Key Learnings

Through this lab, I practiced:

- Identifying IPv4 address classes.
- Understanding historical default subnet masks.
- Recognizing private IPv4 address ranges.
- Distinguishing private and special-purpose addresses.
- Checking IP configurations using `ipconfig`.

## Tools and Technologies

- Cisco Packet Tracer
- IPv4 Addressing
- Subnet Masks
- Private and Special-Purpose IP Addresses

## Lab Results

- Created a basic LAN topology using four PCs and one Cisco 2960 switch.
- Configured four different IPv4 addresses.
- Practiced identifying historical IPv4 address classes.
- Identified private and special-purpose IPv4 addresses.
- Verified PC configurations using `ipconfig`.

## Lab Status

**Completed – IPv4 Address Classes and Private/Special-Purpose IP Address Identification.**

---

**Author:** Arsalan Younis  
**GitHub:** [Arslan-07](https://github.com/Arslan-07)
