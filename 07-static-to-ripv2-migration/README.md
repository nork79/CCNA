# Lab 07 — Static Routing to RIPv2 Migration

Migrating a three-router VLSM network (`130.111.0.0/16`) from manual static routes (`ip route`) to dynamic routing with **RIPv2**.

## Files

- **Packet Tracer Topology:** [`Lab7.pkt`](./Lab7.pkt)
- **CLI Screenshots & Verification:** [`Network Systems Lab 7.docx`](./Network%20Systems%20Lab%207.docx)

## Migration Steps Completed

1. **Audited existing running configuration** on `R104` (`show running-config`) and identified static routes across `R104`, `R105`, and `R106`.
2. **Removed static routes** (`no ip route ...`) on all three routers.
3. **Configured RIPv2** across the VLSM subnets:
   - **`R104`**: `router rip` → `version 2`, networks `130.111.0.0`, `130.111.2.0`, `130.111.4.128`
   - **`R105`**: `router rip` → `version 2`, `no auto-summary`, networks `130.111.4.0`, `130.111.4.128`, `130.111.4.132`
   - **`R106`**: `router rip` → `version 2`, `no auto-summary`, networks `130.111.5.0`, `130.111.6.0`, `130.111.4.132`

## Verification

- **`show ip route` on `R106`**: Confirmed dynamic RIP routes (`R`) learned via `130.111.4.133` on `Serial0/1/1` for `130.111.0.0/23`, `130.111.2.0/23`, `130.111.4.0/25`, and `130.111.4.128/30`, alongside directly connected (`C`) networks (`130.111.4.132/30`, `130.111.5.0/24`, `130.111.6.0/23`).
- **End-to-End Host Test**: Verified connectivity from `T105` via `ping 130.111.6.1` (`4/4` replies, `0%` packet loss).
