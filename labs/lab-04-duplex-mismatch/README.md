# Lab 04 - One slow desk on the second floor (duplex mismatch)

**Date:** 2026-12-24  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** SW2 (2960), PC-SALES  
**Source:** the scenario comes from a CCNA practice bank (lab 4); the run recorded here is my own work on it.

## Scenario

A new office network, built from scratch: router R1-FRONT (2911), two switches SW1 and SW2 (2960), a TFTP backup server, an application server (SRV1), and three PCs. Staff network is 10.10.1.0/24 with the gateway at 10.10.1.1 on R1 Gi0/0.

First day of operation the sales user complains that files take forever to open and the connection sometimes drops. Finance and the other PCs are fine. Only the sales desk is affected.

Relevant part of the topology:

```
PC-SALES ---- Fa0/6 ---- SW2 ---- Fa0/1 ---- SW1 ---- Fa0/24 ---- R1-FRONT Gi0/0
PC-FIN   ---- Fa0/5 ---- SW2
```

| Device | Interface | Address |
|---|---|---|
| SW2 | Fa0/6 | access port, PC-SALES |
| SW2 | Fa0/5 | access port, PC-FIN |
| PC-SALES | Fa0 | 10.10.1.12 /24, gateway 10.10.1.1 |

## What I did

1. Looked at every port on SW2 before touching anything.

```
show interfaces status
```

Fa0/6 came back `disabled`, and its speed and duplex column read 100 and half. Fa0/5, the working finance port on the same switch, read `auto` and `a-full`. One port differs from a healthy port next to it, so that port is the suspect.

2. Brought the port back up.

```
enable
configure terminal
interface fa0/6
 no shutdown
 exit
end
```

3. The link came up but the ping still failed. I compared both ends of the cable instead of guessing: the switch port had been forced to 100 Mbps half duplex, while the PC's network card was set to 100 Mbps full duplex. That is a duplex mismatch. The full duplex side transmits whenever it wants, the half duplex side assumes the wire is free, the frames collide, and the half duplex side keeps retransmitting. On real hardware that shows up as a very slow link; Packet Tracer modelled it as a dead link.

4. Put both ends back to auto and let them negotiate.

```
configure terminal
interface fa0/6
 speed auto
 duplex auto
 exit
end
write memory
```

On PC-SALES the setting is in Config, FastEthernet0, Bandwidth and Duplex: both back to Auto.

## How I verified it

```
show interfaces status
```

Fa0/6 is now `connected` at 100 Mbps with `a-full` duplex, which is Packet Tracer's way of writing auto-negotiated full duplex, and Fa0/5 is unchanged, so I did not disturb the working port.

From PC-SALES:

```
ping 10.10.1.1
```

4 replies out of 4, TTL 255. The gateway is one cable away, so a full reply with no TTL decrement means frames are crossing that link normally again.

## Commands in this lab

| Command | What it does |
|---|---|
| `show interfaces status` | one line per port: connected or disabled, speed, duplex, VLAN |
| `show interfaces fa0/6` | detail for one port, including errors and the negotiated speed and duplex |
| `shutdown` | administratively disables a port |
| `no shutdown` | brings an administratively disabled port back up |
| `speed auto` | lets the port negotiate speed with the far end |
| `duplex auto` | lets the port negotiate duplex with the far end |
| `speed 100` / `duplex half` | forces a value, safe only when both ends are forced to the same one |
| `ping` | tests reachability from a PC or from a device |
| `write memory` | saves the running configuration to NVRAM |

## What this means in a real company

One mismatched port takes down one desk, and the user reports it as "the network is slow", never as "my port negotiated half duplex". The rule that prevents it is simple: leave both ends on auto, or force both ends to the same speed and duplex, never one auto against one forced. On a 48-port switch the same fault hides in the error counters, so the check is always the same order: port status first, then the counters on the suspect port, then compare it with a port that works.
