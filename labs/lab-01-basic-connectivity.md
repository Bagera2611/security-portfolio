
# Lab 01 — Basic connectivity between two networks

**Date:** 2026-11-27
**Track:** CCNA, Cisco Packet Tracer
**Goal:** build two networks and prove end-to-end connectivity through a router.

## What I was given
Three PCs, two switches, one Cisco 2911 router. Network A 192.168.10.0/24, Network B 192.168.20.0/24.

## What I built
- PC0 and PC1 connected to SW1 on LAN A, SW1 uplink to router G0/0
- Router G0/1 to SW2 on LAN B
- PC2 connected to SW2
- IP addresses and default gateways on both LANs

## What I verified
- ping between PC0 and PC1 on the same LAN
- ping across the router to the far network
- tracert showing the router as the hop
- show ip route listing both connected networks
- Packet Tracer simulation mode to watch the encapsulation at each layer

## Faults I hit and fixed
These were deliberate troubleshooting exercises, injected to practise diagnosis.
1. Wrong default gateway on a PC, ping timed out. Corrected the gateway.
2. Router interface administratively down, destination host unreachable. Fixed with no shutdown.

## What I learned
- A PC reaches its own subnet without a gateway, but needs the gateway to leave it.
- Check interface state before blaming addressing.

بعد ما تلصقه دوس الزرار الأخضر Commit changes.
