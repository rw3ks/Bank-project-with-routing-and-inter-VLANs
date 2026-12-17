Bank Network Topology – Main Office and Two Branches
====================================================

This is a Cisco Packet Tracer network design for a bank with:

-   1 Main Office (Headquarters – HQ).
-   2 Branch Offices (Branch 1 and Branch 2).
-   Multiple VLANs at each location.
-   One private IP address block shared across the entire bank.
-   VLSM subnetting to allocate IP addresses efficiently.
-   Static routing only.
-   No DHCP.
-   No VPN.
-   No dynamic routing protocols.
-   Router-on-a-stick for inter-VLAN routing.

## 1. Network devices required

| Device | Quantity | Purpose |
| --- | --- | --- |
| Cisco 2911 Router | 3 | Interconnect offices |
| Cisco 2960 Switch | 3 | Connect end devices |
| PCs | 9 | Three per office |
| Ethernet cables | As required | LAN connections |
| Router WAN links | 2 | Connect branches to HQ |

## 2. IP addressing and VLSM design

We will use:

BANK-WIDE NETWORK

10.10.0.0/16

Subnet mask: 255.255.0.0

This is the parent network for the entire bank.

We will divide it into smaller networks using VLSM.

Each office will have three VLANs:

-   VLAN 10 – Management
-   VLAN 20 – Finance
-   VLAN 30 – Customer Service

We will use /26 for Management and /27 for the other two departments.

### Main Office (HQ)

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.0.0/26 | 255.255.255.192 | 10.10.0.1 |
| 20 | Finance | 10.10.0.64/27 | 255.255.255.224 | 10.10.0.65 |
| 30 | Customer Service | 10.10.0.96/27 | 255.255.255.224 | 10.10.0.97 |

### Branch 1

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.0.128/26 | 255.255.255.192 | 10.10.0.129 |
| 20 | Finance | 10.10.0.192/27 | 255.255.255.224 | 10.10.0.193 |
| 30 | Customer Service | 10.10.0.224/27 | 255.255.255.224 | 10.10.0.225 |

### Branch 2

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.1.0/26 | 255.255.255.192 | 10.10.1.1 |
| 20 | Finance | 10.10.1.64/27 | 255.255.255.224 | 10.10.1.65 |
| 30 | Customer Service | 10.10.1.96/27 | 255.255.255.224 | 10.10.1.97 |

### WAN addressing

We also need small subnets for the connections between routers.

| WAN link | Network | Router interface IPs |
| --- | --- | --- |
| HQ – Branch 1 | 10.10.255.0/30 | HQ: .1, Branch 1: .2 |
| HQ – Branch 2 | 10.10.255.4/30 | HQ: .5, Branch 2: .6 |

Subnet mask for both WAN links: `255.255.255.252`.

## 3. Complete IP addressing overview


**VLSM allocation**

- Main Office: **10.10.0.0 – 10.10.0.127**
- Branch 1: **10.10.0.128 – 10.10.0.255**
- Branch 2: **10.10.1.0 – 10.10.1.127**
- WAN links: **10.10.255.0 – 10.10.255.7**

All allocations belong to the parent network 10.10.0.0/16. No subnet overlaps.

Bank Network Topology – Main Office and Two Branches
====================================================

This is a beginner-friendly Cisco Packet Tracer network design for a bank with:

-   1 Main Office (Headquarters – HQ).

-   2 Branch Offices (Branch 1 and Branch 2).

-   Multiple VLANs at each location.

-   One private IP address block shared across the entire bank.

-   VLSM subnetting to allocate IP addresses efficiently.

-   Static routing only.

-   No DHCP.

-   No VPN.

-   No dynamic routing protocols.

-   Router-on-a-stick for inter-VLAN routing.

We will use Cisco routers and Layer 2 switches.

1. Network topology
===================

The bank will use a hub-and-spoke topology, with the Main Office connecting directly to both branches.

[github.com](https://github.com/Hasendra1/branch-office-network-pt?utm_source=chatgpt.com)

The logical topology will look like this:

Main Office

HQ Router (R1)

G0/0: LAN trunk · G0/1: Branch 1 · G0/2: Branch 2

HQ Switch (SW1)

VLAN 10

Management

VLAN 20

Finance

VLAN 30

Customer Service

Branch 1

R2 Router

SW2 Switch

VLAN 10, 20, 30

Branch 1 PCs

Branch 2

R3 Router

SW3 Switch

VLAN 10, 20, 30

Branch 2 PCs

R1 connects directly to R2 and R3 using separate WAN links.

2. Network devices required
===========================

| Device | Quantity | Purpose |
| --- | --- | --- |
| Cisco 2911 Router | 3 | Interconnect offices |
| Cisco 2960 Switch | 3 | Connect end devices |
| PCs | 9 | Three per office |
| Ethernet cables | As required | LAN connections |
| Router WAN links | 2 | Connect branches to HQ |

You can use Cisco 2911 routers in Packet Tracer because they have multiple Gigabit Ethernet interfaces.

3. IP addressing and VLSM design
================================

Step 1: Choose the main network
-------------------------------

We will use:

BANK-WIDE NETWORK

10.10.0.0/16
============

Subnet mask: 255.255.0.0

This is the parent network for the entire bank.

We will divide it into smaller networks using VLSM.

Step 2: Allocate subnets to each office
---------------------------------------

Each office will have three VLANs:

-   VLAN 10 – Management

-   VLAN 20 – Finance

-   VLAN 30 – Customer Service

We will use /26 for Management and /27 for the other two departments.

### Main Office (HQ)

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.0.0/26 | 255.255.255.192 | 10.10.0.1 |
| 20 | Finance | 10.10.0.64/27 | 255.255.255.224 | 10.10.0.65 |
| 30 | Customer Service | 10.10.0.96/27 | 255.255.255.224 | 10.10.0.97 |

### Branch 1

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.0.128/26 | 255.255.255.192 | 10.10.0.129 |
| 20 | Finance | 10.10.0.192/27 | 255.255.255.224 | 10.10.0.193 |
| 30 | Customer Service | 10.10.0.224/27 | 255.255.255.224 | 10.10.0.225 |

### Branch 2

| VLAN | Department | Network | Subnet mask | Gateway |
| --- | --- | --- | --- | --- |
| 10 | Management | 10.10.1.0/26 | 255.255.255.192 | 10.10.1.1 |
| 20 | Finance | 10.10.1.64/27 | 255.255.255.224 | 10.10.1.65 |
| 30 | Customer Service | 10.10.1.96/27 | 255.255.255.224 | 10.10.1.97 |

### WAN addressing

We also need small subnets for the connections between routers.

| WAN link | Network | Router interface IPs |
| --- | --- | --- |
| HQ – Branch 1 | 10.10.255.0/30 | HQ: .1, Branch 1: .2 |
| HQ – Branch 2 | 10.10.255.4/30 | HQ: .5, Branch 2: .6 |

Subnet mask for both WAN links: `255.255.255.252`.

4. Complete IP addressing overview
----------------------------------

VLSM allocation

Main Office

10.10.0.0 – 10.10.0.127

Branch 1

10.10.0.128 – 10.10.0.255

Branch 2

10.10.1.0 – 10.10.1.127

WAN links

10.10.255.0 – 10.10.255.7

All allocations belong to the parent network 10.10.0.0/16. No subnet overlaps.
