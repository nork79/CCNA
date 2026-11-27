# Lab 10 — Multi-Area OSPFv3 (IPv6)

Design, IOS CLI implementation, and verification of **Multi-Area OSPFv3** for IPv6 across four routers (`R1`–`R4`) spanning Area 101, Area 200, and a contiguous Area 0 backbone.

## Files

- **Packet Tracer Topology:** [`Lab10.pkt`](./Lab10.pkt)
- **Design & Verification Report:** [`Network Systems Lab 10.docx`](./Network%20Systems%20Lab%2010.docx)

## Topology

![OSPFv3 Multi-Area Topology](./assets/ospfv3-topology.png)

## IPv6 Addressing Plan (`2001:DB8:ACAD::/48`)

Each point-to-point serial link receives its own `/64` subnet:

| Router | Interface | Connected To | IPv6 Address / Prefix | OSPF Area |
| :--- | :--- | :--- | :--- | :--- |
| `R1` | `Serial0/0/0` | `R2 S0/0/0` | `2001:DB8:ACAD:1::1/64` | `101` |
| `R2` | `Serial0/0/0` | `R1 S0/0/0` | `2001:DB8:ACAD:1::2/64` | `101` |
| `R2` | `Serial0/1/0` | `R3 S0/0/1` | `2001:DB8:ACAD:2::1/64` | `0` |
| `R3` | `Serial0/0/1` | `R2 S0/1/0` | `2001:DB8:ACAD:2::2/64` | `0` |
| `R2` | `Serial0/0/1` | `R4 S0/0/1` | `2001:DB8:ACAD:3::1/64` | `200` |
| `R4` | `Serial0/0/1` | `R2 S0/0/1` | `2001:DB8:ACAD:3::2/64` | `200` |
| `R4` | `Serial0/0/0` | `R3 S0/0/0` | `2001:DB8:ACAD:4::1/64` | `0` |
| `R3` | `Serial0/0/0` | `R4 S0/0/0` | `2001:DB8:ACAD:4::2/64` | `0` |

## OSPFv3 Router Roles

| Router | Router ID | Areas | Role |
| :--- | :--- | :--- | :--- |
| `R1` | `1.1.1.1` | `101` | Area 101 internal router |
| `R2` | `2.2.2.2` | `0, 101, 200` | ABR for Areas 101 and 200 |
| `R3` | `3.3.3.3` | `0` | Backbone router |
| `R4` | `4.4.4.4` | `0, 200` | ABR between Area 200 and Area 0 |

## Verification

- **Adjacencies & Routing Tables:** `show ipv6 interface brief`, `show ipv6 ospf neighbor` (`FULL` adjacencies), and `show ipv6 route` (confirming `OI` inter-area routes).
- **End-to-End IPv6 Connectivity:** `ping ipv6` from `R1` to `2001:DB8:ACAD:1::2` (`R2`), `2001:DB8:ACAD:2::2` (`R3`), `2001:DB8:ACAD:3::2` (`R4`), and `2001:DB8:ACAD:4::1` (`R4` via Area 0) all succeeded with `100%` (`5/5`) reachability.

<details>
<summary>Verification Screenshots (R1, R3, and End-to-End IPv6 Ping)</summary>

**R1 Status & Routes**
![R1 Verification](./assets/r1-verification.png)

**R3 Status, Neighbors & Routes**
![R3 Verification](./assets/r3-verification.png)

**End-to-End IPv6 Ping Test from R1**
![IPv6 Ping Test](./assets/ipv6-ping-test.png)

</details>
