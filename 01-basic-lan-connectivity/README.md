# Lab 01 — Basic Router & LAN Connectivity

Foundational Cisco Packet Tracer lab establishing Layer 2/Layer 3 connectivity between two Ethernet LANs separated by a single router.

## Files

- **Packet Tracer Topology:** [`Lab1.pkt`](./Lab1.pkt)
- **Lab Write-up & Screenshots:** [`Networks Lab1.pdf`](./Networks%20Lab1.pdf)

## Topology & Addressing

| Device | Interface | IPv4 Address | Subnet Mask | Default Gateway |
| :--- | :--- | :--- | :--- | :--- |
| `Router0` | `FastEthernet0/0` | `192.168.0.1` | `255.255.255.0` | — |
| `Router0` | `FastEthernet0/1` | `192.168.1.1` | `255.255.255.0` | — |
| `PC0` | `FastEthernet0` | `192.168.0.2` | `255.255.255.0` | `192.168.0.1` |
| `PC1` | `FastEthernet0` | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |

*Each PC connects through a dedicated access switch (`Switch0` and `Switch1`) to `Router0`.*

## Configuration Summary

```ios
enable
configure terminal
interface FastEthernet0/0
 ip address 192.168.0.1 255.255.255.0
 no shutdown
exit
interface FastEthernet0/1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
exit
```

## Verification

- Verified reachability from `PC0` (`192.168.0.2`) using `ping` to local gateway `192.168.0.1`, remote router interface `192.168.1.1`, and `PC1` (`192.168.1.2`).
