# Lab 06 — Distance Vector Routing Analysis

Theoretical convergence trace of Distance Vector (Bellman-Ford) routing tables across a four-router weighted topology, paired with the Packet Tracer lab file.

## Files

- **Packet Tracer Topology:** [`Lab6.pkt`](./Lab6.pkt)
- **Routing Calculations:** [`Network Systems Lab 6.docx`](./Network%20Systems%20Lab%206.docx)

## Topology

![Distance Vector Topology](./assets/topology.png)

## Distance Vector Convergence Summary

Iterative Bellman-Ford updates from the initial directly connected distance vectors (`[R1, R2, R3, R4]`):

| Router | Initial Vector | Round 1 Update | Round 2 Update (Converged) |
| :--- | :--- | :--- | :--- |
| **R1** | `[0, 2, 4, ∞]` | `[0, 2, 3, 6]` | `[0, 2, 3, 5]` |
| **R2** | `[2, 0, 1, 4]` | `[2, 0, 1, 3]` | `[2, 0, 1, 3]` |
| **R3** | `[4, 1, 0, 2]` | `[3, 1, 0, 2]` | `[3, 1, 0, 2]` |
| **R4** | `[∞, 4, 2, 0]` | `[6, 3, 2, 0]` | `[5, 3, 2, 0]` |
