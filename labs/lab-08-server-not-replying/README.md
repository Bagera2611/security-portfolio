# Lab 08 - SRV1 does not answer the sales desk (planned exercise)

**Status:** planned exercise. I have not run this one yet. It is written here as the exercise to work through, not as a record of a completed lab.  
**Date:** not yet completed  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** SRV1, PC-SALES, R1-FRONT  
**Source:** the scenario comes from a CCNA practice bank (lab 8); the run will be my own.

## Scenario

Same office network. SRV1 sits on the server network 10.10.50.0/24 at 10.10.50.10, behind R1-FRONT Gi0/2 at 10.10.50.1. The sales desk, PC-SALES at 10.10.1.12, reaches the server every day through the router.

One morning the sales user reports that the application is gone. The server is powered on, the cable is in, the switch port is up, and the router can ping the server without any problem. From the sales PC, nothing.

To make this diagnosable, the fault is planted on purpose: SRV1's default gateway is removed, so the server keeps its address but loses the way back to any other network.

## The exercise

1. Plant the fault: on SRV1, Desktop, IP Configuration, clear the Default Gateway field. Leave the IP address and the mask as they are.
2. Diagnose from the sales desk, nearest first: the gateway, then the target, then the path, then the same test from the router.
3. Fix it, then prove it from the sales desk.

## Diagnosis order and the commands

On PC-SALES, from the nearest device outwards:

```
ping 10.10.1.1
ping 10.10.50.10
tracert 10.10.50.10
arp -a
```

What each result means:

- `ping 10.10.1.1` answers. The PC, its cable, the two switches and the router interface are all fine, so the local network is not the problem.
- `ping 10.10.50.10` fails. The problem is past the router.
- `tracert 10.10.50.10` reaches the router as the first hop and then fails. The packet gets to the router and no further, which rules out the PC side.
- `arp -a` shows the router's MAC address and not the server's, which is normal: the traffic is addressed to the gateway, not to the server.

Then the same test from the other side, on R1-FRONT:

```
ping 10.10.50.10
show ip arp
show ip route
```

What each result means:

- The router's ping answers, so the server is alive and its cable is good.
- `show ip arp` lists the server's MAC address, so the router really is talking to it.
- `show ip route` shows 10.10.50.0/24 as a connected network on Gi0/2.

The conclusion the two sets of results force together: the request arrives and the reply does not come back. A device that can be reached from its own network but cannot answer a device on another network has no default gateway. It knows how to reply to its own subnet directly, and it has nowhere to send anything else.

## The fix

On SRV1, Desktop, IP Configuration:

```
IP Address      : 10.10.50.10
Subnet Mask     : 255.255.255.0
Default Gateway : 10.10.50.1
```

## How it will be verified

From PC-SALES:

```
ping 10.10.50.10
```

Expected: 4 replies out of 4, with a TTL of 127, meaning the reply crossed one router (the server starts at 128, one router takes one off). A TTL of 128 would mean no router was crossed at all, which would mean the two devices are on the same subnet and something in the design is wrong.

From R1-FRONT, to confirm the router still reaches the server:

```
ping 10.10.50.10
show ip interface brief
```

## Commands in this lab

| Command | What it does |
|---|---|
| `ping 10.10.1.1` | tests the local gateway, the nearest thing that can fail |
| `ping 10.10.50.10` | tests the actual target from the client |
| `tracert 10.10.50.10` | shows the hops the packet reaches before it stops |
| `arp -a` | shows which MAC addresses the PC has resolved, which tells you where it is sending traffic |
| `show ip arp` | the router's equivalent, proving whether the router has talked to the server |
| `show ip route` | confirms the server network is connected and on which interface |
| `show ip interface brief` | confirms the router interface facing the servers is up |

## What this means in a real company

"Ping from the router" is the single most useful split in troubleshooting: it separates a dead server from a server that answers the wrong network. A host with no gateway, a wrong gateway or a gateway on the wrong subnet produces the exact symptom in this lab, a machine that looks healthy to everyone standing next to it and unreachable to everyone who matters. The other lesson is the order of the checks: gateway first, target second, path third, then the same target from the router, so that every step removes half of the remaining possibilities instead of adding another guess.
