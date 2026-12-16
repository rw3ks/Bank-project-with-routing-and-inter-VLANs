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

5. Main Office router configuration (R1)
========================================

We will use router-on-a-stick. The router's G0/0 interface connects to the HQ switch using a trunk.

The router will also connect to both branches.

Assumed connections:

-   G0/0 → SW1

-   G0/1 → R2

-   G0/2 → R3

Configuration:

bash

```

enable
configure terminal

hostname R1-HQ

! LAN interface
interface gigabitEthernet 0/0
 no shutdown
 exit

! VLAN 10 - Management
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 10.10.0.1 255.255.255.192
 exit

! VLAN 20 - Finance
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 10.10.0.65 255.255.255.224
 exit

! VLAN 30 - Customer Service
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 10.10.0.97 255.255.255.224
 exit

! WAN to Branch 1
interface gigabitEthernet 0/1
 ip address 10.10.255.1 255.255.255.252
 no shutdown
 exit

! WAN to Branch 2
interface gigabitEthernet 0/2
 ip address 10.10.255.5 255.255.255.252
 no shutdown
 exit

! Static routes to Branch 1
ip route 10.10.0.128 255.255.255.192 10.10.255.2
ip route 10.10.0.192 255.255.255.224 10.10.255.2
ip route 10.10.0.224 255.255.255.224 10.10.255.2

! Static routes to Branch 2
ip route 10.10.1.0 255.255.255.192 10.10.255.6
ip route 10.10.1.64 255.255.255.224 10.10.255.6
ip route 10.10.1.96 255.255.255.224 10.10.255.6

end
write memory

```

6. Branch 1 router configuration (R2)
=====================================

Assumed connections:

-   G0/0 → SW2

-   G0/1 → R1

Configuration:

bash

```

enable
configure terminal

hostname R2-BRANCH1

! LAN interface
interface gigabitEthernet 0/0
 no shutdown
 exit

! VLAN 10 - Management
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 10.10.0.129 255.255.255.192
 exit

! VLAN 20 - Finance
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 10.10.0.193 255.255.255.224
 exit

! VLAN 30 - Customer Service
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 10.10.0.225 255.255.255.224
 exit

! WAN connection to HQ
interface gigabitEthernet 0/1
 ip address 10.10.255.2 255.255.255.252
 no shutdown
 exit

! Default route to HQ
ip route 0.0.0.0 0.0.0.0 10.10.255.1

end
write memory

```

7. Branch 2 router configuration (R3)
=====================================

Assumed connections:

-   G0/0 → SW3

-   G0/1 → R1

Configuration:

bash

```

enable
configure terminal

hostname R3-BRANCH2

! LAN interface
interface gigabitEthernet 0/0
 no shutdown
 exit

! VLAN 10 - Management
interface gigabitEthernet 0/0.10
 encapsulation dot1Q 10
 ip address 10.10.1.1 255.255.255.192
 exit

! VLAN 20 - Finance
interface gigabitEthernet 0/0.20
 encapsulation dot1Q 20
 ip address 10.10.1.65 255.255.255.224
 exit

! VLAN 30 - Customer Service
interface gigabitEthernet 0/0.30
 encapsulation dot1Q 30
 ip address 10.10.1.97 255.255.255.224
 exit

! WAN connection to HQ
interface gigabitEthernet 0/1
 ip address 10.10.255.6 255.255.255.252
 no shutdown
 exit

! Default route to HQ
ip route 0.0.0.0 0.0.0.0 10.10.255.5

end
write memory

```

8. Main Office switch configuration (SW1)
=========================================

The switch will have three VLANs.

We will assign:

-   Fa0/1–Fa0/3 to Management.

-   Fa0/4–Fa0/6 to Finance.

-   Fa0/7–Fa0/9 to Customer Service.

-   G0/1 to the router as a trunk.

Configuration:

bash

```

enable
configure terminal

hostname SW1-HQ

! Create VLANs
vlan 10
 name MANAGEMENT
 exit

vlan 20
 name FINANCE
 exit

vlan 30
 name CUSTOMER_SERVICE
 exit

! Management ports
interface range fastEthernet 0/1-3
 switchport mode access
 switchport access vlan 10
 exit

! Finance ports
interface range fastEthernet 0/4-6
 switchport mode access
 switchport access vlan 20
 exit

! Customer Service ports
interface range fastEthernet 0/7-9
 switchport mode access
 switchport access vlan 30
 exit

! Trunk to R1
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
 exit

end
write memory

```

9. Branch 1 switch configuration (SW2)
======================================

bash

```

enable
configure terminal

hostname SW2-BRANCH1

vlan 10
 name MANAGEMENT
 exit

vlan 20
 name FINANCE
 exit

vlan 30
 name CUSTOMER_SERVICE
 exit

interface range fastEthernet 0/1-3
 switchport mode access
 switchport access vlan 10
 exit

interface range fastEthernet 0/4-6
 switchport mode access
 switchport access vlan 20
 exit

interface range fastEthernet 0/7-9
 switchport mode access
 switchport access vlan 30
 exit

! Trunk to R2
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
 exit

end
write memory

```

10. Branch 2 switch configuration (SW3)
=======================================

bash

```

enable
configure terminal

hostname SW3-BRANCH2

vlan 10
 name MANAGEMENT
 exit

vlan 20
 name FINANCE
 exit

vlan 30
 name CUSTOMER_SERVICE
 exit

interface range fastEthernet 0/1-3
 switchport mode access
 switchport access vlan 10
 exit

interface range fastEthernet 0/4-6
 switchport mode access
 switchport access vlan 20
 exit

interface range fastEthernet 0/7-9
 switchport mode access
 switchport access vlan 30
 exit

! Trunk to R3
interface gigabitEthernet 0/1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30
 no shutdown
 exit

end
write memory

```

11. Configure PCs manually (No DHCP)
====================================

Since we are not using DHCP, every PC must have a manually configured IP address.

Here are sample addresses.

| Location | PC | IP address | Gateway |
| --- | --- | --- | --- |
| HQ | PC1 Management | 10.10.0.2 | 10.10.0.1 |
| HQ | PC2 Finance | 10.10.0.66 | 10.10.0.65 |
| HQ | PC3 Customer Service | 10.10.0.98 | 10.10.0.97 |
| Branch 1 | PC4 Management | 10.10.0.130 | 10.10.0.129 |
| Branch 1 | PC5 Finance | 10.10.0.194 | 10.10.0.193 |
| Branch 1 | PC6 Customer Service | 10.10.0.226 | 10.10.0.225 |
| Branch 2 | PC7 Management | 10.10.1.2 | 10.10.1.1 |
| Branch 2 | PC8 Finance | 10.10.1.66 | 10.10.1.65 |
| Branch 2 | PC9 Customer Service | 10.10.1.98 | 10.10.1.97 |

For each PC:

1.  Open the PC.

2.  Select Desktop.

3.  Select IP Configuration.

4.  Choose Static.

5.  Enter the IP address.

6.  Enter the correct subnet mask.

7.  Enter the default gateway.

Example for HQ PC1:

[community.cisco.com](https://community.cisco.com/t5/other-network-architecture-subjects/one-router-not-sending-message/td-p/3935884?utm_source=chatgpt.com)

12. Testing and verification
============================

After configuring all devices, you need to confirm that the network is working.

A. Verify VLANs
---------------

On each switch:

bash

```
show vlan brief
```

You should see VLANs 10, 20 and 30.

B. Verify trunk connections
---------------------------

On each switch:

bash

```
show interfaces trunk
```

You should see the router-facing interface operating as a trunk and carrying VLANs 10, 20 and 30.

C. Verify router interfaces
---------------------------

On each router:

bash

```
show ip interface brief
```

Check that all configured interfaces show `up/up`.

D. Verify routing tables
------------------------

On R1:

bash

```
show ip route
```

You should see:

-   Connected HQ VLAN networks.

-   Connected WAN networks.

-   Static routes to Branch 1.

-   Static routes to Branch 2.

On R2 and R3, you should see their connected networks and a static default route.

E. Test connectivity using ping
-------------------------------

Try the following tests:

| Source | Destination | Expected result |
| --- | --- | --- |
| HQ Management PC | HQ Finance PC | Successful |
| HQ Management PC | Branch 1 Management PC | Successful |
| HQ Finance PC | Branch 2 Finance PC | Successful |
| Branch 1 Management PC | Branch 2 Management PC | Successful |
| Branch 2 Customer Service PC | HQ Customer Service PC | Successful |

Example:

bash

```
ping 10.10.0.130
```

This tests connectivity from HQ PC1 to Branch 1 PC4.

You can also test the gateway:

bash

```
ping 10.10.0.1
```

13. Important network concepts you have implemented
===================================================

| Concept | Implementation |
| --- | --- |
| Network topology | Hub-and-spoke |
| IP addressing | Private IPv4 |
| Subnetting | VLSM |
| Routing | Static routing |
| VLANs | VLAN 10, 20, 30 |
| Inter-VLAN routing | Router-on-a-stick |
| WAN connectivity | Point-to-point Ethernet |
| IP assignment | Manual/static |
| DHCP | Not used |
| VPN | Not used |
| Dynamic routing | Not used |

14\. Recommended improvements for a real bank
=============================================

This is a good educational starting point, but a real banking environment needs additional security and resilience.

Consider adding:

-   ACLs to restrict communication between departments.

-   Port security to limit unauthorized devices.

-   SSH instead of Telnet for device management.

-   Switch port shutdown on unused ports.

-   Firewall protection at network boundaries.

-   Redundant WAN links and backup network equipment.

-   Separate security controls for banking servers and sensitive financial systems.

In particular, the current design allows routing between all VLANs. VLAN separation alone does not prevent departments from communicating with each other.

15\. Your final project checklist
---------------------------------

Project progress

0/11
====

Create three routers and three switches in Packet Tracer.

Connect R1 to R2 and R3.

Connect each router to its local switch.

Create VLANs 10, 20 and 30 on all switches.

Configure router-on-a-stick on all routers.

Assign static IP addresses to all PCs.

Configure static routes on all three routers.

Verify trunk connections.

Verify routing tables.

Ping between all three offices.

Save all router and switch configurations.

My recommendation: Build this topology in Cisco Packet Tracer first, following the configurations in order. Start with the HQ, then Branch 1, then Branch 2. Test connectivity at every stage rather than configuring everything at once.

This gives you a solid entry-level networking project demonstrating subnetting, VLANs, inter-VLAN routing, WAN connectivity and static routing.
