# Lab 04 — VLSM IPv4 Subnetting Design

Variable Length Subnet Masking (VLSM) exercise carving a Class B network block (`130.111.0.0/16`) into right-sized subnets for LAN segments and point-to-point router links.

## Files

- **Packet Tracer Topology:** [`Lab4.pkt`](./Lab4.pkt)
- **VLSM Design Worksheet:** [`Network Systems Lab 4.docx`](./Network%20Systems%20Lab%204.docx)

## VLSM Addressing Plan (`130.111.0.0/16`)

Subnets are allocated in descending order of host requirements:

| Segment | Requirement | Network Address | Subnet Mask | Broadcast Address | Assigned Router IP(s) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **D1** | 500 hosts | `130.111.0.0/23` | `255.255.254.0` | `130.111.1.255` | `130.111.0.1` |
| **D3** | 400 hosts | `130.111.2.0/23` | `255.255.254.0` | `130.111.3.255` | `130.111.2.1` |
| **D2** | 150 hosts | `130.111.4.0/24` | `255.255.255.0` | `130.111.4.255` | `130.111.4.1` |
| **R1 → R2** | 2 hosts (P2P) | `130.111.5.0/30` | `255.255.255.252` | `130.111.5.3` | `R1`: `130.111.5.1`, `R2`: `130.111.5.2` |
| **R2 → R3** | 2 hosts (P2P) | `130.111.5.4/30` | `255.255.255.252` | `130.111.5.7` | `R2`: `130.111.5.5`, `R3`: `130.111.5.6` |
