# CCNA & Network Systems Labs

A structured collection of completed **Cisco Packet Tracer** lab topologies (`.pkt`), Cisco IOS CLI configurations, and technical lab documentation covering core CCNA-level routing and IP addressing concepts.

Each lab is organized into its own folder with a GitHub-rendered `README.md`, original Packet Tracer simulation file, and accompanying documentation/diagrams.

---

## Skills & Protocols Demonstrated

| Domain | Competencies & Technologies | Labs |
| :--- | :--- | :--- |
| **IP Addressing & Subnetting** | IPv4/IPv6 addressing, Variable Length Subnet Masking (VLSM `/23`, `/24`, `/30`), `/48` → `/64` IPv6 link allocation | [Lab 01](./01-basic-lan-connectivity/), [Lab 04](./04-vlsm-ipv4-subnetting/), [Lab 10](./10-multi-area-ospfv3-ipv6/) |
| **Routing Theory** | Distance Vector (Bellman-Ford) convergence tables, Dijkstra's Shortest Path First (SPF) tree derivation | [Lab 06](./06-distance-vector-routing/), [Lab 08](./08-dijkstra-spf-and-multi-area-ospfv2/) |
| **Dynamic Routing (IPv4)** | Static-to-RIPv2 migration (`version 2`, `no auto-summary`), Multi-Area OSPFv2, Area 0 backbone bridging & ABR design | [Lab 07](./07-static-to-ripv2-migration/), [Lab 08](./08-dijkstra-spf-and-multi-area-ospfv2/) |
| **Dynamic Routing (IPv6)** | Multi-Area OSPFv3 (`ipv6 unicast-routing`, router IDs, interface-level areas, `FULL` adjacency & `OI` route verification) | [Lab 10](./10-multi-area-ospfv3-ipv6/) |
| **Tooling & Verification** | Cisco Packet Tracer, Cisco IOS CLI (`show ip route`, `show ipv6 route`, `show ipv6 ospf neighbor`, `ping`, `ping ipv6`) | All Labs |

---

## Repository Structure

```text
CCNA/
├── 01-basic-lan-connectivity/               # Router FastEthernet setup, static host IPs, ICMP ping tests
├── 03-packet-tracer-topology/               # Packet Tracer topology file
├── 04-vlsm-ipv4-subnetting/                 # VLSM subnet design from 130.111.0.0/16 (/23, /24, /30)
├── 06-distance-vector-routing/              # Bellman-Ford routing table convergence & topology
├── 07-static-to-ripv2-migration/            # Static route removal & RIPv2 configuration across VLSM subnets
├── 08-dijkstra-spf-and-multi-area-ospfv2/   # Dijkstra SPF derivation + multi-area OSPFv2 Area 0 bridging
├── 10-multi-area-ospfv3-ipv6/               # Multi-area IPv6 OSPFv3 (Areas 0, 101, 200) & verification
├── .gitignore
└── README.md
```

---

## Lab Index

| Lab Folder | Focus Area | Key Highlight | Files |
| :--- | :--- | :--- | :--- |
| **[01-basic-lan-connectivity](./01-basic-lan-connectivity/)** | Basic LAN & Router Setup | Dual-LAN `Router0` CLI setup & end-to-end `ping` verification | [README](./01-basic-lan-connectivity/README.md) · [Lab1.pkt](./01-basic-lan-connectivity/Lab1.pkt) · [PDF](./01-basic-lan-connectivity/Networks%20Lab1.pdf) |
| **[03-packet-tracer-topology](./03-packet-tracer-topology/)** | Packet Tracer Topology | Completed `.pkt` simulation file | [README](./03-packet-tracer-topology/README.md) · [Lab3.pkt](./03-packet-tracer-topology/Lab3.pkt) |
| **[04-vlsm-ipv4-subnetting](./04-vlsm-ipv4-subnetting/)** | VLSM Subnetting | Class B (`130.111.0.0/16`) allocation for 500/400/150-host LANs + `/30` WAN links | [README](./04-vlsm-ipv4-subnetting/README.md) · [Lab4.pkt](./04-vlsm-ipv4-subnetting/Lab4.pkt) · [DOCX](./04-vlsm-ipv4-subnetting/Network%20Systems%20Lab%204.docx) |
| **[06-distance-vector-routing](./06-distance-vector-routing/)** | Distance Vector Routing | Round-by-round Bellman-Ford convergence across `R1`–`R4` | [README](./06-distance-vector-routing/README.md) · [Lab6.pkt](./06-distance-vector-routing/Lab6.pkt) · [DOCX](./06-distance-vector-routing/Network%20Systems%20Lab%206.docx) |
| **[07-static-to-ripv2-migration](./07-static-to-ripv2-migration/)** | Static → RIPv2 Migration | Replaced static `ip route` entries with `RIPv2` (`no auto-summary`) across `R104`–`R106` | [README](./07-static-to-ripv2-migration/README.md) · [Lab7.pkt](./07-static-to-ripv2-migration/Lab7.pkt) · [DOCX](./07-static-to-ripv2-migration/Network%20Systems%20Lab%207.docx) |
| **[08-dijkstra-spf-and-multi-area-ospfv2](./08-dijkstra-spf-and-multi-area-ospfv2/)** | Dijkstra SPF & Multi-Area OSPFv2 | 7-node SPF calculation + OSPF Area 101/200 bridging via Area 0 ABR `R103` | [README](./08-dijkstra-spf-and-multi-area-ospfv2/README.md) · [Lab8.pkt](./08-dijkstra-spf-and-multi-area-ospfv2/Lab8.pkt) · [DOCX](./08-dijkstra-spf-and-multi-area-ospfv2/Network%20Systems%20Lab%208.docx) |
| **[10-multi-area-ospfv3-ipv6](./10-multi-area-ospfv3-ipv6/)** | Multi-Area OSPFv3 (IPv6) | IPv6 `/64` link addressing (`2001:DB8:ACAD::/48`) across Areas 0, 101, and 200 with ABRs `R2` & `R4` | [README](./10-multi-area-ospfv3-ipv6/README.md) · [Lab10.pkt](./10-multi-area-ospfv3-ipv6/Lab10.pkt) · [DOCX](./10-multi-area-ospfv3-ipv6/Network%20Systems%20Lab%2010.docx) |

---

## How to Use

1. Install **Cisco Packet Tracer** (available via [Cisco Networking Academy](https://www.netacad.com/)).
2. Open any `.pkt` file inside its lab folder to inspect device topologies, running configurations, and packet simulation behavior.
3. View each folder's `README.md` on GitHub for addressing plans, CLI command summaries, topology diagrams, and verification outputs without needing to download the `.docx` files.
