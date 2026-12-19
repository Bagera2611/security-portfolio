# Lab 09 — Subnetting a /24 into four equal subnets

**Date:** 2026-12-19
**Lab source:** CCNA 100-lab practice bank, Lab 9
**Environment:** Cisco Packet Tracer, Router 2911 (R1)

## Scenario
An advertising company has one network, 172.16.8.0/24, and needs four separate networks: management, design, accounting and servers.

## Task
1. Work out the new prefix, the usable addresses per subnet, and each subnet's network, broadcast and usable range.
2. Create four loopbacks on R1 using the first usable address of each subnet.
3. Confirm all four appear in the routing table as connected.
4. Report: if six networks were needed instead of four, which prefix and why.

## Subnetting
Splitting a /24 into 4 equal subnets needs 2 borrowed bits, so the new prefix is /26.

Block size = 256 − 192 = 64, so the subnets start at .0, .64, .128 and .192.

| Subnet | Network | First usable | Last usable | Broadcast |
|--------|---------|--------------|-------------|-----------|
| Management | 172.16.8.0/26 | .1 | .62 | .63 |
| Design | 172.16.8.64/26 | .65 | .126 | .127 |
| Accounting | 172.16.8.128/26 | .129 | .190 | .191 |
| Servers | 172.16.8.192/26 | .193 | .254 | .255 |

Each subnet has 64 addresses, 62 usable.

## Configuration
```
interface loopback 1
 ip address 172.16.8.1 255.255.255.192
interface loopback 2
 ip address 172.16.8.65 255.255.255.192
interface loopback 3
 ip address 172.16.8.129 255.255.255.192
interface loopback 4
 ip address 172.16.8.193 255.255.255.192
interface gi0/1
 ip address 203.0.113.6 255.255.255.252
 no shutdown
write memory
```

## Verification
`show ip route` shows four connected /26 entries:

```
C 172.16.8.0/26   is directly connected, Loopback1
C 172.16.8.64/26  is directly connected, Loopback2
C 172.16.8.128/26 is directly connected, Loopback3
C 172.16.8.192/26 is directly connected, Loopback4
```

`show ip interface brief` shows Loopback1–4 up/up with their addresses. No overlap errors when entering the addresses. Configuration saved with `write memory`.

## Six networks instead of four
Six subnets need 3 borrowed bits, because 2 bits only give 4 subnets while 3 bits give 8 — enough for 6 with two spare. That makes the prefix /27, with 32 addresses and 30 usable per subnet.

## What this maps to in a real company
One flat network means every department shares the same broadcast domain: broadcast traffic reaches everyone, and there is no clean boundary between staff and servers. Splitting into per-department subnets keeps broadcast local, makes ACLs between departments possible, and gives each team its own address range to manage.
