# Lab 08 — Dijkstra's SPF Algorithm & Multi-Area OSPFv2

Two-part lab combining link-state shortest-path theory (**Dijkstra's SPF**) with a hands-on **Multi-Area OSPFv2** implementation demonstrating **Area 0 backbone bridging**.

## Files

- **Packet Tracer Topology:** [`Lab8.pkt`](./Lab8.pkt)
- **Lab Report & IOS Commands:** [`Network Systems Lab 8.docx`](./Network%20Systems%20Lab%208.docx)

---

## Part 1 — Dijkstra's Shortest Path First (SPF)

![SPF Graph](./assets/spf-graph.png)

Computed the shortest-path tree rooted at `R5` across `R1`–`R7`:

| Destination | Shortest Path from `R5` | Total Cost |
| :--- | :--- | :--- |
| `R1` | `R5 → R4 → R2 → R1` | `10` |
| `R2` | `R5 → R4 → R2` | `6` |
| `R3` | `R5 → R4 → R2 → R3` | `7` |
| `R4` | `R5 → R4` | `2` |
| `R6` | `R5 → R6` | `4` |
| `R7` | `R5 → R6 → R7` | `7` |

---

## Part 2 — Multi-Area OSPFv2 & Area 0 Bridging

![OSPFv2 Topology](./assets/ospf-topology.png)

### Addressing & Area Design

| Router & Port | Network | IP Address / Mask | OSPF Area Progression |
| :--- | :--- | :--- | :--- |
| `R101` `f0/0` | `N1` (`10.1.2.0/24`) | `10.1.2.1 / 255.255.255.0` | Area `101` |
| `R101` `s0/0/0` | `N2` (`10.1.1.0/30`) | `10.1.1.1 / 255.255.255.252` | Area `101` |
| `R102` `f0/0` | `N4` (`172.16.2.0/24`) | `172.16.2.1 / 255.255.255.0` | Area `101` |
| `R102` `s0/0/0` | `N2` (`10.1.1.0/30`) | `10.1.1.2 / 255.255.255.252` | Area `101` |
| `R102` `s0/0/1` | `N8` (`172.16.3.0/30`) | `172.16.3.2 / 255.255.255.252` | Area `101` |
| `R102` `s0/1/0` | `N3` (`192.168.10.8/30`) | `192.168.10.9 / 255.255.255.252` | Area `101` → Area `200` |
| `R103` `f0/0` | `N5` (`192.168.1.0/24`) | `192.168.1.1 / 255.255.255.0` | Area `101` → Area `0` |
| `R103` `s0/0/0` | `N7` (`192.168.10.4/30`) | `192.168.10.6 / 255.255.255.252` | Area `101` |
| `R103` `s0/0/1` | `N3` (`192.168.10.8/30`) | `192.168.10.10 / 255.255.255.252` | Area `101` → Area `200` |
| `R104` `f0/0` | `N6` (`172.16.1.0/24`) | `172.16.1.1 / 255.255.255.0` | Area `101` |
| `R104` `s0/0/0` | `N7` (`192.168.10.4/30`) | `192.168.10.5 / 255.255.255.252` | Area `101` |
| `R104` `s0/0/1` | `N8` (`172.16.3.0/30`) | `172.16.3.1 / 255.255.255.252` | Area `101` |

### Key Concept Demonstrated

1. All interfaces are initially placed into **Area 101** for full intra-area reachability.
2. Moving link `N3` (`192.168.10.8/30`) on `R102` and `R103` into **Area 200** isolates it from Area 101 because non-backbone OSPF areas cannot exchange routes directly without Area 0.
3. Moving `192.168.1.0/24` on `R103` into **Area 0** promotes `R103` to an **Area Border Router (ABR)**, bridging Area 101 and Area 200 via the backbone.
