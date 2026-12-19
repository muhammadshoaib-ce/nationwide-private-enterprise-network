<a name="top"></a>

<div align="center">

# Nationwide Private Enterprise Network

**A private ring WAN joining five offices across Pakistan, with VLANs, OSPF, DHCP, SSH and customer data isolation, built entirely in Cisco Packet Tracer**

![Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-OSPF%20Area%200-4F46E5?style=for-the-badge)
![Course](https://img.shields.io/badge/Course-Computer%20Communication%20%26%20Networks-7C3AED?style=for-the-badge)
![Devices](https://img.shields.io/badge/Devices-46-E53935?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

<img src="diagrams/cover.jpeg" alt="Nationwide Private Enterprise Network" width="100%">

**Complex Engineering Problem (CEP), Assignment No. 4, Fall 2026**
Department of Computer Engineering, Bahria University Islamabad

</div>

---

<details>
<summary><b>Table of Contents</b></summary>
<br>

- [Overview](#overview)
- [The Problem](#the-problem)
- [Design Assumptions](#design-assumptions)
- [Build Pipeline](#build-pipeline)
- [Step 1: Choose the WAN Topology](#step-1-choose-the-wan-topology)
- [Step 2: Plan the Architecture](#step-2-plan-the-architecture)
- [Step 3: Choose the Hardware and Media](#step-3-choose-the-hardware-and-media)
- [Step 4: IP Addressing and VLAN Plan](#step-4-ip-addressing-and-vlan-plan)
- [Step 5: Inter-VLAN Routing](#step-5-inter-vlan-routing)
- [Step 6: OSPF Routing for Low Latency](#step-6-ospf-routing-for-low-latency)
- [Step 7: DHCP](#step-7-dhcp)
- [Step 8: Device and Switch Security](#step-8-device-and-switch-security)
- [Step 9: Data Service for Other Organisations](#step-9-data-service-for-other-organisations)
- [Step 10: End to End Connectivity](#step-10-end-to-end-connectivity)
- [Step 11: Failure Testing](#step-11-failure-testing)
- [Cost and Latency Analysis](#cost-and-latency-analysis)
- [All Test Results](#all-test-results)
- [Conclusion](#conclusion)
- [Every Parameter and Why](#every-parameter-and-why)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [References](#references)
- [Authors](#authors)

</details>

---

## Overview

A company has offices in the federal capital and in all four provincial capitals: **Islamabad, Lahore, Karachi, Peshawar and Quetta**. It wants a new LAN in every office and its own private network joining them, so that company data never travels over the public internet.

This project designs that network and builds it in Cisco Packet Tracer. It answers four questions:

1. **How should five cities be joined?** A ring of five leased circuits, so there are always two paths between any two offices.
2. **How does traffic take the fastest path?** OSPF with the cost of every link set from the real distance between the cities.
3. **How is each office organised?** VLANs for staff, finance, servers, management and customers, with the router doing inter-VLAN routing and DHCP.
4. **How can other organisations store data here safely?** A separate customer VLAN and address block, two data centre servers, and an access control list that lets the customer reach only those two servers.

> [!NOTE]
> Every output on this page is a real screenshot from the finished simulation. All ten routers and switches were configured **only through the IOS command line**. The graphical interface was used only to place devices, connect cables and set addresses on end hosts. Latency values are **calculated** from distance, because Packet Tracer does not model the delay of a long cable.

<div align="right"><a href="#top">Back to top</a></div>

---

## The Problem

| No. | Requirement | How it is met | Where |
|:--:|---|---|---|
| R1 | New LAN in every office | One router and one access switch per office, with VLANs per department | [Step 2](#step-2-plan-the-architecture), [Step 4](#step-4-ip-addressing-and-vlan-plan) |
| R2 | Company's own private network | Five dedicated serial circuits forming a ring. No internet connection anywhere | [Step 1](#step-1-choose-the-wan-topology) |
| R3 | Cost effective | One circuit more than a star buys full link redundancy. One router and one Layer 2 switch per site | [Cost](#cost-and-latency-analysis) |
| R4 | Robust, quick recovery from failure | Two paths between every pair of offices. OSPF reroutes by itself. Tested | [Step 11](#step-11-failure-testing) |
| R5 | Carry and store data of other organisations | Customer VLAN at Lahore, HTTP and FTP servers in two cities, access control list | [Step 9](#step-9-data-service-for-other-organisations) |
| R6 | Very low latency | OSPF cost set from real distance, so traffic takes the shortest physical path | [Step 6](#step-6-ospf-routing-for-low-latency) |
| R7 | Assume computers per office | Stated below and used to size every subnet | [Assumptions](#design-assumptions) |

<div align="right"><a href="#top">Back to top</a></div>

---

## Design Assumptions

The assignment asks the designer to assume the size of each office.

| Office | Role | Computers | Staff | Finance | Servers | PCs in the simulation |
|---|---|:--:|:--:|:--:|:--:|:--:|
| Islamabad (ISB) | Head office, Data Centre 1 | 300 | 200 | 100 | 1 | 4 + 2 |
| Lahore (LHR) | Regional office, customer area | 200 | 130 | 70 | 0 | 3 + 2 |
| Karachi (KHI) | Data Centre 2 | 200 | 130 | 70 | 1 | 3 + 2 |
| Peshawar (PSH) | Branch office | 100 | 70 | 30 | 0 | 2 + 1 |
| Quetta (QTA) | Branch office | 100 | 70 | 30 | 0 | 2 + 1 |
| **Total** | | **900** | **600** | **300** | **2** | **14 + 8** |

> [!IMPORTANT]
> Placing 900 PCs in Packet Tracer shows nothing extra, so the simulation uses **one PC for about every 50 users** and keeps the same proportion between offices. The addressing, VLANs, routing and security are **full size** and are not scaled down.

Other assumptions:

- The WAN links are **leased point to point circuits**. The company owns the routers at both ends. This is what a serial link in Packet Tracer represents.
- Distances are approximate road distances along the main motorway corridors. They are used only to set OSPF cost and to calculate latency.
- **One customer organisation** is modelled, connected at the Lahore office.

<div align="right"><a href="#top">Back to top</a></div>

---

## Build Pipeline

The network was built in this order, and the sections below follow the same order.

```
Step 1    Choose the WAN topology          ->  ring of five circuits
Step 2    Plan the architecture            ->  one router + one switch per office
Step 3    Choose hardware and media        ->  Cisco 2911, 2960-24TT, Server-PT
Step 4    IP addressing and VLAN plan      ->  10.site.vlan.host, VLSM, /30 on WAN
Step 5    Inter-VLAN routing               ->  router on a stick, 802.1Q
Step 6    OSPF routing                     ->  area 0, cost = km / 10
Step 7    DHCP                             ->  router is the DHCP server
Step 8    Device and switch security       ->  SSH only, port security, VLAN 999
Step 9    Data service for customers       ->  VLAN 40, two servers, ACL
Step 10   End to end connectivity          ->  ping, traceroute, TTL checks
Step 11   Failure testing                  ->  link down, router down
```

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 1: Choose the WAN Topology

**Goal:** decide how many circuits to buy and which cities to join directly.

<div align="center">
<img src="diagrams/01-generic-ring-topology.svg" alt="Ring principle" width="70%">
</div>

In a ring every node has two links, so there are always **two independent paths** between any two nodes. If one link breaks, traffic goes the other way round.

### Five layouts compared

| Topology | Circuits | Paths between two offices | Survives one circuit failure | Serial ports per router |
|---|:--:|:--:|:--:|:--:|
| Star (hub at Islamabad) | 4 | 1 | No | 4 at hub, 1 at each branch |
| Daisy chain or tree | 4 | 1 | No | 1 or 2 |
| **Ring (selected)** | **5** | **2** | **Yes** | **2** |
| Partial mesh | 6 | 2 or more | Yes | 2 or 3 |
| Full mesh | 10 | 4 | Yes | 4 |

> ### Selected: Ring, Peshawar - Islamabad - Lahore - Karachi - Quetta - Peshawar
> The ring order follows the map of Pakistan, so each circuit joins two neighbouring cities. It costs **one circuit more than a star** but gives **two paths instead of one**, which is the cheapest way to get link redundancy. Every router needs exactly two serial ports, so one HWIC-2T card per router is enough. A star hub would need four ports and would be a single point of failure for the whole WAN.

### What the ring protects against

| Failure | Effect | Protected? |
|---|---|---|
| One WAN circuit fails | Traffic reroutes the other way round the ring. All five offices stay connected | **Yes, fully** |
| One office router fails | The ring becomes a chain. The other four offices stay connected. The office whose router failed is offline | **Partly.** The network survives, that one site does not |

Both cases were tested in [Step 11](#step-11-failure-testing).

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 2: Plan the Architecture

**Goal:** give every office the same simple structure so the design is easy to build and to troubleshoot.

<div align="center">
<img src="diagrams/02-network-architecture.svg" alt="Network architecture" width="85%">
</div>

Every office has the same three layers: **WAN** (router on the ring), **access** (one switch) and **VLANs**. Only Islamabad and Karachi have VLAN 30 for servers, and only Lahore has VLAN 40 for the customer.

### The network as built

<div align="center">
<img src="screenshots/fig-03-packet-tracer-topology-annotated.png" alt="Packet Tracer topology" width="100%">
</div>

The complete network in Packet Tracer. Each office sits in its own coloured box with its VLANs and subnets. The red lines are the five serial WAN links.

<details>
<summary><b>Clean topology diagram (draw.io)</b></summary>
<br>
<div align="center">
<img src="diagrams/ring-wan-topology.png" alt="Ring WAN topology" width="100%">
</div>

The editable source is [`diagrams/ring-wan-topology.drawio`](diagrams/ring-wan-topology.drawio). Open it at [app.diagrams.net](https://app.diagrams.net).
</details>

### Device and cable inventory

| Device | Model | Qty | Cable | Qty |
|---|---|:--:|---|:--:|
| Router | Cisco 2911 with HWIC-2T | 5 | Serial DCE (WAN ring) | 5 |
| Access switch | Cisco 2960-24TT | 5 | Copper straight through (router to switch trunk) | 5 |
| Server | Server-PT | 2 | Copper straight through (host access) | 26 |
| End user PC | PC-PT | 22 | Console (rollover) | 10 |
| Customer PC | PC-PT | 2 | | |
| Console terminal | PC-PT | 10 | | |
| **Total** | | **46** | **Total** | **46** |

The ten console terminals are not user computers. They give local command line access to a device when the WAN is down and SSH cannot be used. A real network would use a console server for this; Packet Tracer has none, so one terminal per device plays the same role.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 3: Choose the Hardware and Media

**Goal:** pick the cheapest devices that still support every feature the design needs.

### Router: Cisco 2911 with HWIC-2T

| Feature the design needs | Supported by the 2911 |
|---|:--:|
| 802.1Q subinterfaces, so one LAN port serves every VLAN | Yes |
| OSPF with a cost set by hand on each interface | Yes |
| Built in DHCP server | Yes |
| Extended access control lists | Yes |
| SSH with local user accounts | Yes |
| HWIC slot for serial WAN ports | Yes |

The **HWIC-2T** card gives exactly **two serial ports**. In a ring every router has exactly two WAN neighbours, so two ports is exactly what is needed. A bigger card would leave ports unused, a smaller one would not close the ring.

### Switch: Cisco 2960-24TT

A Layer 2 access switch with 24 FastEthernet ports and 2 GigabitEthernet uplinks. It supports VLANs, 802.1Q trunking, port security and a management SVI, which is everything the access layer needs. The router does all the routing, so a Layer 3 switch would add cost and nothing else.

### Servers

Two **Server-PT** devices, **ISB-SRV** in Islamabad and **KHI-SRV** in Karachi, run HTTP and FTP for the customer. Two cities are used so the service is still reachable from a second location.

### Transmission medium

| Link | Cable in Packet Tracer | What it represents | Qty |
|---|---|---|:--:|
| Router to router (WAN) | Serial DCE | Leased point to point carrier circuit | 5 |
| Router to switch | Copper straight through | Cat 6 UTP carrying an 802.1Q trunk | 5 |
| Host to switch | Copper straight through | Cat 6 UTP access link | 26 |
| Console terminal to device | Console (rollover) | RS-232 console cable | 10 |

Copper UTP is used inside the offices because distances are short and it is the cheapest medium for the speed needed. The WAN circuits are leased, so the company does not pay to lay cable between cities.

### Software

| Software | Where | Purpose |
|---|---|---|
| Cisco IOS 15.1 | Five 2911 routers | Routing, DHCP, access control list, SSH |
| Cisco IOS 15.0 | Five 2960-24TT switches | VLANs, trunking, port security, SSH |
| HTTP and FTP services | ISB-SRV and KHI-SRV | Web access and file storage for the customer |

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 4: IP Addressing and VLAN Plan

**Goal:** give every device an address that tells you where it is just by reading it.

### The address structure

All company networks use the private block **10.0.0.0/8**. It leaves three free octets, so every address reads like a location:

```
10 . X . V . H
     |   |   |
     |   |   +--  host number
     |   +------  VLAN
     +----------  site:  1 Islamabad, 2 Lahore, 3 Karachi, 4 Peshawar, 5 Quetta
```

For example, **10.3.20.11** is Karachi, VLAN 20 (finance), host 11.

### Subnet sizes (VLSM)

| Subnet type | Prefix | Usable hosts | Why this size |
|---|:--:|:--:|---|
| Staff and finance VLANs | /24 | 254 | Largest department is 200 computers |
| Server, management and customer VLANs | /28 | 14 | Only a few devices each |
| Router to router WAN links | **/30** | **2** | A point to point link needs exactly two addresses, none wasted |
| Router loopbacks | /32 | 1 | One address used as the OSPF router ID |

### VLAN plan

| VLAN | Name | Subnet | Mask | Present at | Purpose |
|:--:|---|---|---|---|---|
| 10 | STAFF | 10.X.10.0/24 | 255.255.255.0 | All sites | General staff computers |
| 20 | FINANCE | 10.X.20.0/24 | 255.255.255.0 | All sites | Finance, kept apart from staff |
| 30 | SERVERS | 10.X.30.0/28 | 255.255.255.240 | ISB, KHI | Data centre servers |
| 40 | CUSTOMER | 172.16.40.0/28 | 255.255.255.240 | LHR only | Customer organisation hosts |
| 99 | MGMT | 10.X.99.0/28 | 255.255.255.240 | All sites | Switch management address |
| 998 | NATIVE | no IP address | - | All sites | Trunk native VLAN, carries no user data |
| 999 | UNUSED | no IP address | - | All sites | All spare ports, shut down |

<div align="center">
<img src="diagrams/03-vlan-segmentation.svg" alt="VLAN segmentation" width="75%">
</div>

Each VLAN is its own broadcast domain on the same switch. A broadcast from a staff PC reaches only other staff PCs, never finance or the server.

> [!NOTE]
> The customer uses **172.16.40.0/28**, a different private block. This keeps the customer outside the company address plan, so the isolation rule in [Step 9](#step-9-data-service-for-other-organisations) can block the whole company with one line: `10.0.0.0 0.255.255.255`.

### LAN subnets at each site

| Site | VLAN 10 STAFF | VLAN 20 FINANCE | VLAN 30 SERVERS | VLAN 40 CUSTOMER | VLAN 99 MGMT |
|---|---|---|---|---|---|
| Islamabad | 10.1.10.0/24 | 10.1.20.0/24 | 10.1.30.0/28 | - | 10.1.99.0/28 |
| Lahore | 10.2.10.0/24 | 10.2.20.0/24 | - | 172.16.40.0/28 | 10.2.99.0/28 |
| Karachi | 10.3.10.0/24 | 10.3.20.0/24 | 10.3.30.0/28 | - | 10.3.99.0/28 |
| Peshawar | 10.4.10.0/24 | 10.4.20.0/24 | - | - | 10.4.99.0/28 |
| Quetta | 10.5.10.0/24 | 10.5.20.0/24 | - | - | 10.5.99.0/28 |

The default gateway is always **.1** (the router subinterface). The switch management address is always **.2**.

### WAN links, all /30

| Link | Network | DCE end, S0/0/1 | DTE end, S0/0/0 | Distance | OSPF cost |
|---|---|---|---|:--:|:--:|
| WAN1 Peshawar to Islamabad | 10.255.0.0/30 | PSH-R 10.255.0.1 | ISB-R 10.255.0.2 | 180 km | 18 |
| WAN2 Islamabad to Lahore | 10.255.0.4/30 | ISB-R 10.255.0.5 | LHR-R 10.255.0.6 | 400 km | 40 |
| WAN3 Lahore to Karachi | 10.255.0.8/30 | LHR-R 10.255.0.9 | KHI-R 10.255.0.10 | 1250 km | 125 |
| WAN4 Karachi to Quetta | 10.255.0.12/30 | KHI-R 10.255.0.13 | QTA-R 10.255.0.14 | 750 km | 75 |
| WAN5 Quetta to Peshawar | 10.255.0.16/30 | QTA-R 10.255.0.17 | PSH-R 10.255.0.18 | 950 km | 95 |

> **One rule for all five links:** Serial0/0/1 always faces the next office clockwise, is always the **DCE** end, always carries `clock rate 64000` and always takes the **lower** address. Serial0/0/0 is always the DTE end and takes the higher address. No guesswork during configuration.

### Loopbacks (OSPF router IDs)

| Router | ISB-R | LHR-R | KHI-R | PSH-R | QTA-R |
|---|:--:|:--:|:--:|:--:|:--:|
| Loopback0 | 10.255.255.1 | 10.255.255.2 | 10.255.255.3 | 10.255.255.4 | 10.255.255.5 |

### Switch port plan, same on all five switches

| Ports | Use |
|---|---|
| Fa0/1 to Fa0/8 | VLAN 10 STAFF |
| Fa0/9 to Fa0/16 | VLAN 20 FINANCE |
| Fa0/17 to Fa0/20 | VLAN 30 SERVERS (ISB, KHI) or VLAN 40 CUSTOMER (LHR) |
| Fa0/21 to Fa0/24, Gi0/2 | VLAN 999, shut down |
| Gi0/1 | 802.1Q trunk to the router |

<details>
<summary><b>Every host, its port and its address</b></summary>
<br>

| Host | Site | VLAN | Port | Address | Method |
|---|---|:--:|---|---|:--:|
| ISB-PC1 to ISB-PC4 | Islamabad | 10 | Fa0/1 to Fa0/4 | 10.1.10.11 onward | DHCP |
| ISB-FIN1, ISB-FIN2 | Islamabad | 20 | Fa0/9, Fa0/10 | 10.1.20.11 onward | DHCP |
| ISB-SRV | Islamabad | 30 | Fa0/17 | 10.1.30.10 /28 | Static |
| LHR-PC1 to LHR-PC3 | Lahore | 10 | Fa0/1 to Fa0/3 | 10.2.10.11 onward | DHCP |
| LHR-FIN1, LHR-FIN2 | Lahore | 20 | Fa0/9, Fa0/10 | 10.2.20.11 onward | DHCP |
| CUST-PC1, CUST-PC2 | Lahore | 40 | Fa0/17, Fa0/18 | 172.16.40.10, .11 /28 | Static |
| KHI-PC1 to KHI-PC3 | Karachi | 10 | Fa0/1 to Fa0/3 | 10.3.10.11 onward | DHCP |
| KHI-FIN1, KHI-FIN2 | Karachi | 20 | Fa0/9, Fa0/10 | 10.3.20.11 onward | DHCP |
| KHI-SRV | Karachi | 30 | Fa0/17 | 10.3.30.10 /28 | Static |
| PSH-PC1, PSH-PC2 | Peshawar | 10 | Fa0/1, Fa0/2 | 10.4.10.11 onward | DHCP |
| PSH-FIN1 | Peshawar | 20 | Fa0/9 | 10.4.20.11 | DHCP |
| QTA-PC1, QTA-PC2 | Quetta | 10 | Fa0/1, Fa0/2 | 10.5.10.11 onward | DHCP |
| QTA-FIN1 | Quetta | 20 | Fa0/9 | 10.5.20.11 | DHCP |

</details>

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 5: Inter-VLAN Routing

**Goal:** let VLANs talk to each other through the router, without buying a Layer 3 switch.

<div align="center">
<img src="diagrams/04-inter-vlan-routing.svg" alt="Inter-VLAN routing" width="75%">
</div>

Each router has one physical LAN port, **G0/0**, split into **802.1Q subinterfaces**, one per VLAN. Each subinterface holds the default gateway of its own VLAN. This is called **router on a stick**.

```
interface GigabitEthernet0/0.10
 description STAFF
 encapsulation dot1Q 10
 ip address 10.1.10.1 255.255.255.0
!
interface GigabitEthernet0/0.998
 description NATIVE-NO-IP
 encapsulation dot1Q 998 native
```

On the switch side, Gi0/1 is the trunk:

```
interface GigabitEthernet0/1
 description TRUNK-TO-ISB-R
 switchport trunk native vlan 998
 switchport trunk allowed vlan 10,20,30,99,998
 switchport mode trunk
 switchport nonegotiate
```

### Proof

<div align="center">
<img src="screenshots/fig-08-isb-r-interface-summary.png" alt="ISB-R interface summary" width="80%">
</div>

`show ip interface brief` on ISB-R. All five subinterfaces, both serial interfaces and the loopback are **up/up** with the planned addresses.

<div align="center">

| Same VLAN: TTL 128 | Different VLAN: TTL 127 |
|:--:|:--:|
| <img src="screenshots/fig-26-ping-same-vlan-ttl-128.png" width="100%"> | <img src="screenshots/fig-27-ping-different-vlan-ttl-127.png" width="100%"> |

</div>

**Left:** a ping to a PC in the same VLAN comes back with **TTL 128**. No router was crossed, so the traffic stayed inside the switch.
**Right:** a ping to a PC in a different VLAN on the same switch comes back with **TTL 127**. The packet went through the router once. That is inter-VLAN routing working.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 6: OSPF Routing for Low Latency

**Goal:** make every packet take the shortest physical path, and reroute by itself when a link fails.

### Why OSPF

| Option | Verdict |
|---|---|
| Static routes | Rejected. Cannot recover from a failure by itself |
| **OSPF, single area 0** | **Selected.** Open standard, learns about a failure at once, and the cost of each link can be set by hand |

Five routers and about 25 subnets fit easily in one area. Extra areas would add configuration with no benefit.

### The cost rule

> [!IMPORTANT]
> By default every serial link has the **same** OSPF cost, so OSPF would pick the path with the **fewest routers**, not the **shortest distance**. To fix this, every WAN link cost is set by hand:
>
> **OSPF cost = road distance in km / 10**
>
> This is how the **very low latency** requirement is met.

| WAN link | Distance | Cost | WAN link | Distance | Cost |
|---|:--:|:--:|---|:--:|:--:|
| Peshawar to Islamabad | 180 km | 18 | Karachi to Quetta | 750 km | 75 |
| Islamabad to Lahore | 400 km | 40 | Quetta to Peshawar | 950 km | 95 |
| Lahore to Karachi | 1250 km | 125 | **Total ring length** | **3530 km** | |

<div align="center">
<img src="diagrams/05-ospf-routing-concept.svg" alt="OSPF routing concept" width="75%">
</div>

Islamabad to Karachi: via Lahore costs 40 + 125 + 1 = **166**, via Peshawar and Quetta costs 18 + 95 + 75 + 1 = **189**. OSPF picks the cheaper one, which is also the shorter one. The **+1** is the default cost of the LAN interface at the far end.

### OSPF configuration (ISB-R)

```
interface Serial0/0/1
 ip ospf cost 40
 clock rate 64000
!
router ospf 1
 router-id 10.255.255.1
 passive-interface default
 no passive-interface Serial0/0/0
 no passive-interface Serial0/0/1
 network 10.1.0.0 0.0.255.255 area 0
 network 10.255.0.0 0.0.0.3 area 0
 network 10.255.0.4 0.0.0.3 area 0
 network 10.255.255.1 0.0.0.0 area 0
```

`passive-interface default` stops OSPF hello packets going into the user VLANs. Only the two serial links are made active. The LAN subnets are still advertised.

### Path selected for each office pair (from the live routing tables)

| Traffic between | Path selected | Metric | Other way round | Metric |
|---|---|:--:|---|:--:|
| Islamabad and Karachi | via Lahore | **166** | via Peshawar and Quetta | 189 |
| Islamabad and Quetta | via Peshawar | **114** | via Lahore and Karachi | 241 |
| Lahore and Quetta | via Islamabad and Peshawar | **154** | via Karachi | 201 |
| Peshawar and Karachi | via Quetta | **171** | via Islamabad and Lahore | 184 |
| Lahore and Peshawar | via Islamabad | **59** | via Karachi and Quetta | 296 |

In every case the shorter physical path wins.

### Proof

<div align="center">

| DCE end, carries the clock | DTE end, takes the clock |
|:--:|:--:|
| <img src="screenshots/fig-09-lhr-r-serial-dce-clock-rate.png" width="100%"> | <img src="screenshots/fig-10-lhr-r-serial-dte.png" width="100%"> |

</div>

`show controllers` on LHR-R. **Left:** Serial0/0/1 is the **DCE** end with `clock rate 64000`. **Right:** Serial0/0/0 is the **DTE** end. The rule from Step 4 is confirmed at hardware level.

<div align="center">

| ISB-R neighbours | PSH-R neighbours |
|:--:|:--:|
| <img src="screenshots/fig-11-isb-r-ospf-neighbors.png" width="100%"> | <img src="screenshots/fig-12-psh-r-ospf-neighbors.png" width="100%"> |

</div>

`show ip ospf neighbor`. Each router has **exactly two neighbours in FULL state**, one on each serial link. The same was confirmed on all five routers, which is what closes the ring.

<div align="center">
<img src="screenshots/fig-13-isb-r-ospf-routing-table.png" alt="ISB-R routing table" width="80%">
</div>

`show ip route ospf` on ISB-R. Remote subnets are learned with the metrics the cost plan predicts, for example Lahore at **41** and Karachi at **166**.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 7: DHCP

**Goal:** give every staff and finance PC its address automatically, with no extra server hardware.

Each router is the **DHCP server** for the staff and finance VLANs at its own site. Address assignment keeps working even if the WAN is down.

```
ip dhcp excluded-address 10.1.10.1 10.1.10.10
!
ip dhcp pool ISB-VLAN10-STAFF
 network 10.1.10.0 255.255.255.0
 default-router 10.1.10.1
 dns-server 10.1.30.10
```

| Setting | Value | Why |
|---|---|---|
| Excluded range | .1 to .10 | Reserves .1 for the gateway and a few for fixed devices later |
| First lease | .11 | First address after the excluded range |
| Pools | 10, two per router | One for staff, one for finance |
| Clients served | 22 PCs | 6 ISB, 5 LHR, 5 KHI, 3 PSH, 3 QTA |

Servers and customer PCs use **static** addresses. A service must always be at the same address, and the access control list refers to the server addresses directly.

### Proof

<div align="center">

| ISB-R bindings | LHR-R bindings |
|:--:|:--:|
| <img src="screenshots/fig-14-isb-r-dhcp-bindings.png" width="100%"> | <img src="screenshots/fig-15-lhr-r-dhcp-bindings.png" width="100%"> |

</div>

`show ip dhcp binding`. **Left:** four staff clients from 10.1.10.11 and two finance clients from 10.1.20.11. **Right:** three staff and two finance clients at Lahore. Together the five routers served all 22 PCs.

<div align="center">
<img src="screenshots/fig-16-isb-r-dhcp-conflict-list-empty.png" alt="DHCP conflict list" width="70%">
</div>

`show ip dhcp conflict` is **empty**, so no address was handed out twice.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 8: Device and Switch Security

**Goal:** protect the devices themselves, every switch port and every trunk.

<div align="center">
<img src="diagrams/07-network-security-concept.svg" alt="Security concept" width="85%">
</div>

Where each security control sits, following customer traffic into the company network.

### Device access, same on all ten routers and switches

| Measure | Configured as | Why |
|---|---|---|
| Privileged mode password | `enable secret` | Stored as a hash, not readable in the config |
| Local user account | `username admin privilege 15 secret` | Every login is tied to a named account |
| SSH only | `transport input ssh` with `login local` | Telnet sends passwords in clear text, so it is refused |
| RSA key | 1024 bit on all ten devices | Needed before SSH will run |
| Console and encryption | console password, `service password-encryption` | Protects local access and hides plain text passwords |

### Port security, on all 26 connected ports

```
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation restrict
```

| Setting | Effect |
|---|---|
| `maximum 1` | Only the computer that belongs on the port can use it |
| `sticky` | The switch learns and keeps that MAC address by itself, nothing typed by hand |
| `violation restrict` | Traffic from any other device is dropped and counted, but the port stays up, so one mistake does not take a port out of service |

### Unused ports and VLAN hardening

| Measure | Why |
|---|---|
| Every unused port in **VLAN 999** and **shut down** | An empty office socket leads nowhere |
| Native VLAN moved from 1 to **998** | Untagged frames from an attacker land in a VLAN with no data and no address |
| `interface Vlan1` shut down | The default VLAN is not used anywhere |
| `switchport nonegotiate` on trunks | A device cannot trick the switch into forming a trunk |

### Proof

<div align="center">

| ISB-SW VLAN table | LHR-SW VLAN table |
|:--:|:--:|
| <img src="screenshots/fig-17-isb-sw-vlan-table.png" width="100%"> | <img src="screenshots/fig-18-lhr-sw-vlan-table.png" width="100%"> |

</div>

`show vlan brief`. **Left:** Islamabad has VLAN 30 for its server and all spare ports parked in VLAN 999. **Right:** Lahore has VLAN 40 for the customer and no VLAN 30. The plan is applied per site, not copied.

<div align="center">
<img src="screenshots/fig-19-lhr-sw-trunk-status.png" alt="LHR-SW trunk" width="80%">
</div>

`show interfaces trunk` on LHR-SW: 802.1Q, native VLAN **998**, and VLAN 40 in the allowed list.

<div align="center">

| Port security status | Sticky MAC addresses |
|:--:|:--:|
| <img src="screenshots/fig-20-isb-sw-port-security.png" width="100%"> | <img src="screenshots/fig-21-isb-sw-sticky-mac-addresses.png" width="100%"> |

</div>

**Left:** every connected port allows one MAC address with the restrict action, and no violations have happened. **Right:** the MAC addresses ISB-SW learned by itself, each on its own port in the correct VLAN.

<div align="center">

| SSH login works | Telnet is refused |
|:--:|:--:|
| <img src="screenshots/fig-22-ssh-login-to-switch.png" width="100%"> | <img src="screenshots/fig-23-telnet-refused.png" width="100%"> |

</div>

**Left:** SSH from a staff PC to the switch at 10.1.99.2 with the `admin` account. **Right:** Telnet to the same address is closed at once.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 9: Data Service for Other Organisations

**Goal:** let a customer organisation store and read its data on company servers, without ever reaching company computers.

### How it works

| Part | What it is |
|---|---|
| Customer network | VLAN 40, **172.16.40.0/28**, at the Lahore office |
| Customer PCs | CUST-PC1 172.16.40.10, CUST-PC2 172.16.40.11 |
| Storage service | **FTP** on ISB-SRV (10.1.30.10) and KHI-SRV (10.3.30.10) |
| Web service | **HTTP** on the same two servers |
| Path | Across the private WAN only. The network has no internet connection at all |
| Protection | Extended ACL `CUSTOMER-FILTER`, inbound on LHR-R G0/0.40 |

Two servers in two cities mean the customer can still reach its data if one site is cut off.

### The access control list

```
ip access-list extended CUSTOMER-FILTER
 permit tcp 172.16.40.0 0.0.0.15 host 10.1.30.10 eq 20
 permit tcp 172.16.40.0 0.0.0.15 host 10.1.30.10 eq ftp
 permit tcp 172.16.40.0 0.0.0.15 host 10.1.30.10 eq www
 permit tcp 172.16.40.0 0.0.0.15 host 10.3.30.10 eq 20
 permit tcp 172.16.40.0 0.0.0.15 host 10.3.30.10 eq ftp
 permit tcp 172.16.40.0 0.0.0.15 host 10.3.30.10 eq www
 permit icmp 172.16.40.0 0.0.0.15 host 10.1.30.10 echo
 permit icmp 172.16.40.0 0.0.0.15 host 10.3.30.10 echo
 deny   ip  172.16.40.0 0.0.0.15 10.0.0.0 0.255.255.255
 permit ip  any any
!
interface GigabitEthernet0/0.40
 ip access-group CUSTOMER-FILTER in
```

| Lines | What they do |
|---|---|
| 1 to 6 | Customer may reach the two servers, and only those two, on FTP and HTTP |
| 7 and 8 | Customer may ping the same two servers, useful for testing |
| 9 | Customer is blocked from **every other 10.x.x.x address**, which is the whole company |
| 10 | Anything else is allowed, so new customer services can be added later without weakening company security |

The list is applied **inbound** on the customer subinterface, so it is checked the moment customer traffic enters the router, before any routing decision.

> [!NOTE]
> `0.0.0.15` is the **wildcard mask** for a /28. It matches all 16 addresses from 172.16.40.0 to 172.16.40.15, so the rule covers every customer PC, not just one.

### Proof

<div align="center">

| Customer pings the Islamabad server | Customer opens the web page on it |
|:--:|:--:|
| <img src="screenshots/fig-28-customer-ping-islamabad-server.png" width="100%"> | <img src="screenshots/fig-29-customer-http-islamabad-server.png" width="100%"> |

</div>

**Left:** CUST-PC1 reaches ISB-SRV across the WAN. **Right:** CUST-PC1 opens the HTTP service on ISB-SRV. Both are permitted.

<div align="center">

| Customer blocked from a staff PC | CUST-PC2: allowed and blocked |
|:--:|:--:|
| <img src="screenshots/fig-30-customer-blocked-from-staff-pc.png" width="100%"> | <img src="screenshots/fig-31-customer-pc2-allowed-and-blocked.png" width="100%"> |

</div>

**Left:** CUST-PC1 tries to reach a company staff PC and the router replies **destination unreachable**. That is the deny line at work. **Right:** CUST-PC2 in one window. Both servers are reachable and a staff PC is not, so the rule covers the whole customer block.

<div align="center">
<img src="screenshots/fig-32-acl-match-counters.png" alt="ACL match counters" width="80%">
</div>

`show access-lists` on LHR-R. Both the permit lines and the deny line have **match counters**, which proves the list is active and filtering.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 10: End to End Connectivity

**Goal:** prove that any office can reach any other office, and that traffic takes the shortest path.

<div align="center">

| Ping, Peshawar to Karachi | Traceroute, Peshawar to Karachi |
|:--:|:--:|
| <img src="screenshots/fig-24-ping-peshawar-to-karachi.png" width="100%"> | <img src="screenshots/fig-25-traceroute-peshawar-to-karachi.png" width="100%"> |

</div>

**Left:** a Peshawar PC pings a Karachi PC on the far side of the ring. The first request times out while ARP resolves the address, which is normal.
**Right:** the traceroute goes **through Quetta** (1700 km, cost 171) and **not** through Islamabad and Lahore (1830 km, cost 184). The distance based cost plan is controlling the path.

<div align="right"><a href="#top">Back to top</a></div>

---

## Step 11: Failure Testing

**Goal:** show what happens when a link breaks and when a whole router dies.

<div align="center">
<img src="diagrams/06-wan-link-failure.svg" alt="WAN link failure" width="80%">
</div>

The expected result before the test: when the Islamabad to Lahore link fails, Peshawar to Lahore should go the long way round and its metric should rise from **59** to **296**.

### Test A: one WAN link fails

The Islamabad to Lahore circuit was cut by shutting down Serial0/0/1 on ISB-R:

```
ISB-R(config)# interface serial0/0/1
ISB-R(config-if)# shutdown
```

<div align="center">

| Before: via Islamabad | After: via Quetta and Karachi |
|:--:|:--:|
| <img src="screenshots/fig-34-traceroute-before-link-failure.png" width="100%"> | <img src="screenshots/fig-35-traceroute-after-link-failure.png" width="100%"> |

</div>

**Left:** before the failure, Peshawar reaches Lahore through Islamabad, the short path at metric 59.
**Right:** after the failure, the same traceroute goes the other way round the ring, through **Quetta, Karachi and Lahore**. Nothing was changed by hand.

<div align="center">
<img src="screenshots/fig-36-psh-r-routing-table-metric-296.png" alt="Metric 296" width="80%">
</div>

PSH-R routing table after the failure. The metric to Lahore is **296 = 95 + 75 + 125 + 1**, exactly the cost of the long way round.

> **Result:** the link failure is fully covered. All five offices stay connected.

### Test B: one whole router fails

All active interfaces of ISB-R were shut down to act as if the Islamabad router had failed completely.

<div align="center">
<img src="screenshots/fig-37-psh-r-after-router-failure.png" alt="After router failure" width="80%">
</div>

| Measure on PSH-R | Before | After |
|---|:--:|:--:|
| OSPF neighbours | 2 | **1** |
| Subnets in the routing table | 32 | **24** |
| Lahore reachable | Yes | **Yes** |

> **Result:** the other four offices stay connected because the ring becomes a chain. A PC in Islamabad reaches nothing, because its own router is down. This is the expected behaviour of a ring with one router per office, and it is stated openly in [Limitations](#limitations).

To restore after either test:

```
ISB-R(config-if)# no shutdown
```

<div align="right"><a href="#top">Back to top</a></div>

---

## Cost and Latency Analysis

### Cost

No currency figures are given because real circuit and equipment prices were not available. The table shows each decision that controls cost.

| Cost driver | Decision | Effect |
|---|---|---|
| Number of leased circuits | Ring with five | One more than the minimum of four. A full mesh needs ten |
| Length of circuits | Each joins neighbouring cities | Total ring 3530 km. In a star every branch needs a long circuit back to Islamabad |
| Serial ports per router | Two, one HWIC-2T card | No larger or second card needed anywhere |
| Routers per office | One | Lowest possible count. Redundancy comes from the ring, not extra hardware |
| Switch type | Layer 2 access | Routing is on the router, so no Layer 3 switch |
| DHCP | Router does it | No separate server or licence in any office |
| Addressing | Private only, /30 on WAN | No public addresses bought, none wasted on point to point links |
| Internet | None | Fully private WAN, no subscription |

### Latency

> [!WARNING]
> These values are **calculated, not measured**. Packet Tracer does not model the delay of a long distance cable, so its ping times mean nothing in the real world and are not used anywhere.

Light in optical fibre covers about 200 km per millisecond, so the calculation uses **5 microseconds per km**. This is propagation delay only.

| Office pair | Path chosen by OSPF | Distance | One way delay | If forced the other way |
|---|---|:--:|:--:|:--:|
| Islamabad to Peshawar | direct | 180 km | 0.90 ms | 16.75 ms |
| Islamabad to Lahore | direct | 400 km | 2.00 ms | 15.65 ms |
| Islamabad to Quetta | via Peshawar | 1130 km | 5.65 ms | 12.00 ms |
| Islamabad to Karachi | via Lahore | 1650 km | 8.25 ms | 9.40 ms |
| Lahore to Peshawar | via Islamabad | 580 km | 2.90 ms | 14.75 ms |
| Lahore to Karachi | direct | 1250 km | 6.25 ms | 11.40 ms |
| Lahore to Quetta | via Islamabad, Peshawar | 1530 km | 7.65 ms | 10.00 ms |
| Karachi to Quetta | direct | 750 km | 3.75 ms | 13.90 ms |
| Karachi to Peshawar | via Quetta | 1700 km | 8.50 ms | 9.15 ms |
| Quetta to Peshawar | direct | 950 km | 4.75 ms | 12.90 ms |
| **Average** | | **1012 km** | **5.06 ms** | |

The simulation cannot show these delays, but it does show the **mechanism** that produces them: every routing table and every traceroute follows the shorter physical path.

<div align="right"><a href="#top">Back to top</a></div>

---

## All Test Results

| No. | Test | Result | Proof |
|:--:|---|:--:|:--:|
| T1 | All interfaces up on all routers and switches | Pass | [Step 5](#step-5-inter-vlan-routing) |
| T2 | Serial DCE and DTE ends confirmed with `show controllers` | Pass | [Step 6](#step-6-ospf-routing-for-low-latency) |
| T3 | Each router has exactly two OSPF neighbours in FULL state | Pass | [Step 6](#step-6-ospf-routing-for-low-latency) |
| T4 | Every router learns all remote subnets by OSPF | Pass | [Step 6](#step-6-ospf-routing-for-low-latency) |
| T5 | OSPF metrics match the configured costs | Pass | [Step 6](#step-6-ospf-routing-for-low-latency) |
| T6 | DHCP serves all 22 client PCs, no conflicts | Pass | [Step 7](#step-7-dhcp) |
| T7 | VLANs, trunks and native VLAN correct on all switches | Pass | [Step 8](#step-8-device-and-switch-security) |
| T8 | Port security active on all 26 connected ports | Pass | [Step 8](#step-8-device-and-switch-security) |
| T9 | SSH login works, Telnet is refused | Pass | [Step 8](#step-8-device-and-switch-security) |
| T10 | Ping between all five offices | Pass | [Step 10](#step-10-end-to-end-connectivity) |
| T11 | Traceroute follows the shorter physical path | Pass | [Step 10](#step-10-end-to-end-connectivity) |
| T12 | Same VLAN traffic stays on the switch, TTL 128 | Pass | [Step 5](#step-5-inter-vlan-routing) |
| T13 | Different VLAN traffic goes through the router, TTL 127 | Pass | [Step 5](#step-5-inter-vlan-routing) |
| T14 | Customer reaches both servers by ping and HTTP | Pass | [Step 9](#step-9-data-service-for-other-organisations) |
| T15 | Customer is blocked from all company computers | Pass | [Step 9](#step-9-data-service-for-other-organisations) |
| T16 | Link failure: traffic reroutes, all offices connected | Pass | [Step 11](#step-11-failure-testing) |
| T17 | Router failure: other four offices connected, failed site offline | Pass, as expected | [Step 11](#step-11-failure-testing) |

**17 of 17 tests passed.**

<div align="right"><a href="#top">Back to top</a></div>

---

## Conclusion

| Question | Answer |
|---|---|
| How are the five offices joined? | **A ring of five leased circuits.** Two paths between every pair, one circuit more than a star |
| How is low latency achieved? | **OSPF cost = km / 10**, so traffic always takes the shortest physical path. Average 5.06 ms one way (calculated) |
| What happens if a link fails? | Traffic goes the other way round the ring by itself. **All offices stay connected** |
| What happens if a router fails? | The other four offices stay connected. **That one site goes offline**, because it has one router |
| How is each office organised? | VLANs for staff, finance, servers, management and customer, routed by the router on a stick |
| How do PCs get addresses? | The **site router** is the DHCP server |
| How is customer data handled? | Customer VLAN at Lahore, FTP and HTTP on servers in **two cities**, ACL blocks the rest of the company |
| How are devices protected? | SSH only, hashed passwords, port security, unused ports shut, native VLAN 998 |

A private network for five offices was designed and built in Cisco Packet Tracer with **46 devices and 46 cables**, every router and switch configured from the command line. All seventeen tests passed. The design meets every requirement in the assignment, and its limits are stated openly below.

<div align="right"><a href="#top">Back to top</a></div>

---

## Every Parameter and Why

| Parameter | Value | Reason |
|---|:--:|---|
| Address block | 10.0.0.0/8 | Private, and three free octets give the site.VLAN.host structure |
| Customer block | 172.16.40.0/28 | Separate private block, so one ACL line can block the whole company |
| User VLAN prefix | /24 | Largest department is 200 computers, a /24 holds 254 |
| Server, MGMT, customer prefix | /28 | 14 usable addresses, enough for a few devices |
| WAN prefix | /30 | Exactly two usable addresses for two routers |
| Loopback | /32, 10.255.255.X | Never goes down, so the OSPF router ID never changes |
| OSPF process and area | 1, area 0 | One area is enough for five routers |
| OSPF cost | km / 10 | Makes the cheapest path the shortest path |
| `passive-interface default` | on | No OSPF hellos into user VLANs |
| Clock rate | 64000 on S0/0/1 | DCE end must supply the clock on a serial link |
| DHCP excluded range | .1 to .10 | Gateway plus spare fixed addresses, first lease .11 |
| Port security maximum | 1 | One computer per port |
| Violation mode | restrict | Drops and counts bad traffic but keeps the port up |
| Native VLAN | 998 | Moved away from VLAN 1, carries no data |
| Unused port VLAN | 999, shut | Empty sockets lead nowhere |
| RSA key | 1024 bit | Needed for SSH |
| Domain name | ccn.cep | Needed to generate the RSA key |

<div align="right"><a href="#top">Back to top</a></div>

---

## Repository Structure

```
nationwide-private-enterprise-network/
|
|-- simulation/
|   `-- nationwide-ring-wan.pkt          <- open this, 46 devices
|
|-- docs/
|   |-- technical-report.docx            full report, editable
|   |-- technical-report.pdf             full report, read only
|   `-- assignment-brief.pdf             original assignment statement
|
|-- diagrams/
|   |-- cover.jpeg                       image at the top of this page
|   |-- ring-wan-topology.drawio         editable topology
|   |-- ring-wan-topology.png            exported topology
|   |-- 01-generic-ring-topology.svg
|   |-- 02-network-architecture.svg
|   |-- 03-vlan-segmentation.svg
|   |-- 04-inter-vlan-routing.svg
|   |-- 05-ospf-routing-concept.svg
|   |-- 06-wan-link-failure.svg
|   `-- 07-network-security-concept.svg
|
|-- screenshots/                         fig-03 to fig-37, numbered as in the report
|
|-- readme.txt                           short guide for anyone opening the folder
`-- README.md
```

| Folder | What is in it |
|---|---|
| `simulation` | The Packet Tracer file. Open this to run the network |
| `docs` | The technical report and the original assignment |
| `diagrams` | Concept diagrams and the editable topology |
| `screenshots` | Every verification output shown on this page |

<div align="right"><a href="#top">Back to top</a></div>

---

## Getting Started

### Requirements

- **Cisco Packet Tracer 8.2** or newer (free with a Cisco Networking Academy account)

### Steps

**1. Clone the repository**

```bash
git clone https://github.com/muhammadshoaib-ce/nationwide-private-enterprise-network.git
```

**2. Open the simulation**

Open `simulation/nationwide-ring-wan.pkt` in Packet Tracer.

**3. Wait for the routers to boot**

> [!WARNING]
> Packet Tracer cold boots every device when a file opens. A PC can ask for DHCP before its router is ready and end up with a **169.254.x.x** address. Wait about 15 seconds, or press **Fast Forward Time** (Alt + D) a few times, then on the PC run:
>
> ```
> ipconfig /renew
> ```
>
> This is a simulator behaviour, not a fault in the design.

**4. Try these tests yourself**

| Test | From | Command |
|---|---|---|
| Cross country ping | PSH-PC1 | `ping 10.3.10.11` |
| Shortest path | PSH-PC1 | `tracert 10.3.10.11` (goes via Quetta) |
| Same VLAN, TTL 128 | ISB-PC1 | `ping` another ISB staff PC |
| Different VLAN, TTL 127 | ISB-PC1 | `ping` an ISB finance PC |
| Customer allowed | CUST-PC1 | `ping 10.1.30.10` |
| Customer blocked | CUST-PC1 | `ping 10.1.10.11` |
| OSPF neighbours | any router | `show ip ospf neighbor` |
| Routing table | any router | `show ip route ospf` |
| ACL counters | LHR-R | `show access-lists` |

Addresses from DHCP can change between runs. Check the real address with `ipconfig` on the target PC first.

**5. Log in to a device**

Access is by **SSH only**. Telnet is refused everywhere.

```
Username:       admin   (privilege 15)
Password:       <ask the authors>
Enable secret:  <ask the authors>
```

| Switch | Management address |
|---|---|
| ISB-SW | 10.1.99.2 |
| LHR-SW | 10.2.99.2 |
| KHI-SW | 10.3.99.2 |
| PSH-SW | 10.4.99.2 |
| QTA-SW | 10.5.99.2 |

From any staff PC: `ssh -l admin 10.1.99.2`. You can also click any console terminal (PC7 to PC16) and open its Terminal for direct access.

<div align="right"><a href="#top">Back to top</a></div>

---

## Limitations

Stated openly, because they affect how the results should be read.

1. **Latency is calculated, not measured.** Packet Tracer does not model cable delay, and OSPF reconvergence time cannot be measured accurately in it.
2. **One router per office.** A site cannot survive the loss of its own router. A second router per site would fix this but is outside the scope of the assignment.
3. **Only one link and one router were failed in testing.** The other four links rely on the same ring behaviour and were not tested one by one.
4. **DNS is advertised but not running.** DHCP hands out 10.1.30.10 as the DNS server, but the DNS service is not enabled, so all tests used IP addresses.
5. **The ACL is stateless.** It filters one direction only. A company PC pinging a customer PC gets no reply, because the reply hits the deny line. This is intended.
6. **Scaled model.** 22 PCs stand in for 900 computers, and one switch per office stands in for several.
7. **One customer only.** A second customer would need its own VLAN, address block and ACL lines.
8. **No load testing.** No bandwidth or traffic load tests were done.

<div align="right"><a href="#top">Back to top</a></div>

---

## Future Work

- Add a second router at each office so a site survives its own router failing
- Enable the DNS service so hosts can be reached by name
- Test the failure of every one of the five links, not just one
- Add a second customer organisation with its own VLAN and ACL
- Move to a Layer 3 switch at the larger offices as user numbers grow
- Add a syslog and NTP server for central logging with correct timestamps

<div align="right"><a href="#top">Back to top</a></div>

---

## References

1. Rekhter Y. et al. **RFC 1918: Address Allocation for Private Internets.** IETF, 1996.
2. Moy J. **RFC 2328: OSPF Version 2.** IETF, 1998.
3. IEEE. **IEEE 802.1Q: Bridges and Bridged Networks (VLAN tagging).**
4. Kurose J.F., Ross K.W. **Computer Networking: A Top-Down Approach.** Pearson.
5. Forouzan B.A. **Data Communications and Networking.** McGraw Hill.
6. Cisco Networking Academy. **CCNA: Switching, Routing and Wireless Essentials**, and **Enterprise Networking, Security and Automation.**
7. Cisco. **Cisco Packet Tracer.** https://www.netacad.com/cisco-packet-tracer

<div align="right"><a href="#top">Back to top</a></div>

---

## Authors

<div align="center">

| Name | Enrolment number |
|---|:--:|
| **Muhammad Shoaib** | 09-132242-032 |

Computer Engineering, BCE-5, Bahria University Islamabad
Computer Communication and Networks, Complex Engineering Problem, Fall 2026
Instructor: Sir Kashif Naseer

[![GitHub](https://img.shields.io/badge/GitHub-muhammadshoaib--ce-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/muhammadshoaib-ce)

</div>

---

<div align="center">

This project is academic coursework. It is a Packet Tracer simulation, not a production network.

<sub>If this repository helped you, a star is appreciated.</sub>

<a href="#top">Back to top</a>

</div>
