# CCNA / Network Systems Packet Tracer Labs

A collection of completed **Cisco Packet Tracer** lab exercises (`.pkt`) and accompanying lab documentation (`.docx`, `.pdf`) covering core CCNA-level networking fundamentals: IPv4/IPv6 addressing, VLSM subnetting, routing algorithms, static-to-dynamic routing migrations, RIPv2, multi-area OSPFv2, and multi-area OSPFv3.

---

## Overview

These labs were completed using **Cisco Packet Tracer** and the **Cisco IOS CLI**, progressing from foundational device connectivity and IP addressing to multi-area IPv4 and IPv6 dynamic routing designs.

### Key Topics Covered

- **LAN/Router Fundamentals:** Device cabling, router FastEthernet interface configuration (`no shutdown`), host static IPv4 addressing, and ICMP `ping` verification.
- **VLSM & IP Subnetting:** Designing variable-length subnet masks (`/23`, `/24`, `/30`) from a Class B address block (`130.111.0.0/16`) for multi-sized LANs and point-to-point router links.
- **Routing Algorithms:** Manual convergence trace of **Distance Vector (Bellman-Ford)** routing tables and **Dijkstra's Shortest Path First (SPF)** algorithm.
- **Dynamic Routing (IPv4):** Removing legacy static routes and configuring **RIPv2** (`version 2`, `no auto-summary`) across VLSM subnets.
- **Multi-Area OSPFv2 (IPv4):** Configuring OSPF areas, splitting links across non-backbone areas (Area 101 & Area 200), and bridging areas via an **Area 0 backbone** and Area Border Router (ABR).
- **Multi-Area OSPFv3 (IPv6):** Designing `/64` point-to-point addressing under `2001:DB8:ACAD::/48`, enabling `ipv6 unicast-routing`, configuring OSPFv3 router IDs and interface-level areas across Areas 0, 101, and 200, and verifying neighbor adjacencies (`FULL`) and inter-area (`OI`) routes.

---

## Lab Inventory

| Lab | Packet Tracer File | Documentation | Summary of Completed Work |
| :--- | :--- | :--- | :--- |
| **Lab 1** | [`Lab1.pkt`](./Lab1.pkt) | [`Networks Lab1.pdf`](./Networks%20Lab1.pdf) | Initial topology setup (`Router0`, 2 switches, 2 PCs), IOS CLI interface addressing (`192.168.0.0/24` & `192.168.1.0/24`), static PC configuration, and `ping` connectivity verification. |
| **Lab 3** | [`Lab3.pkt`](./Lab3.pkt) | — | Completed Cisco Packet Tracer lab file (no separate write-up document included). |
| **Lab 4** | [`Lab4.pkt`](./Lab4.pkt) | [`Network Systems Lab 4.docx`](./Network%20Systems%20Lab%204.docx) | VLSM subnetting plan from `130.111.0.0/16` allocating `/23` subnets (500 and 400 hosts), `/24` subnet (150 hosts), and `/30` point-to-point router links (`R1–R2`, `R2–R3`). |
| **Lab 6** | [`Lab6.pkt`](./Lab6.pkt) | [`Network Systems Lab 6.docx`](./Network%20Systems%20Lab%206.docx) | Distance Vector routing table calculations across a 4-router topology (`R1`–`R4`) showing initial tables and Round 1 / Round 2 convergence updates. |
| **Lab 7** | [`Lab7.pkt`](./Lab7.pkt) | [`Network Systems Lab 7.docx`](./Network%20Systems%20Lab%207.docx) | Migrating routers `R104`, `R105`, and `R106` from static routes (`ip route`) to **RIPv2** across VLSM subnets in `130.111.0.0/16`, verified with `show ip route` and host `ping` tests. |
| **Lab 8** | [`Lab8.pkt`](./Lab8.pkt) | [`Network Systems Lab 8.docx`](./Network%20Systems%20Lab%208.docx) | **Part 1:** Dijkstra's SPF shortest-path calculation from `R5` across a 7-router graph (`R1`–`R7`). **Part 2:** Multi-area **OSPFv2** (`R101`–`R104`) demonstrating Area 101/200 segmentation and Area 0 backbone bridging via ABR `R103`. |
| **Lab 10** | [`Lab10.pkt`](./Lab10.pkt) | [`Network Systems Lab 10.docx`](./Network%20Systems%20Lab%2010.docx) | Multi-area **OSPFv3 (IPv6)** over serial links using `/64` subnets from `2001:DB8:ACAD::/48` across Areas 0, 101, and 200 (`R1`–`R4`), verified via `show ipv6 ospf neighbor`, `show ipv6 route`, and end-to-end `ping ipv6`. |

---

## How to Open the Labs

1. Install **Cisco Packet Tracer** (via [Cisco Networking Academy](https://www.netacad.com/)).
2. Open any `.pkt` file in this repository to inspect the device topology, running configurations, and simulation state.
3. Refer to the corresponding `.docx` or `.pdf` document for the addressing tables, CLI configuration commands, theoretical derivations, and verification screenshots.
