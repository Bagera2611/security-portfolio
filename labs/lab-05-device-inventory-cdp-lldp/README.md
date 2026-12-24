# Lab 05 - A device inventory with no paperwork

**Date:** 2026-12-24  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** R1-FRONT (2911), SW1 (2960), SW2 (2960)  
**Source:** the scenario comes from a CCNA practice bank (lab 5); the run recorded here is my own work on it.

## Scenario

Same office network: R1-FRONT, SW1, SW2, an ISP router, SRV1, a TFTP server, PC1, PC-FIN and PC-SALES. The network works, but there is not a single document describing it.

Management wants a full inventory: which device connects to which, on which port, and what model each one is. Nobody is allowed to unplug anything to find out, so the switches and the router have to answer the question themselves.

| Link | Local port | Far end |
|---|---|---|
| R1-FRONT to SW1 | Gi0/0 | SW1 Fa0/24 |
| R1-FRONT to ISP | Gi0/1 | ISP Gi0/0 |
| SW1 to SW2 | Fa0/1 | SW2 Fa0/1 |
| SW1 to TFTP-SRV | Fa0/2 | server Fa0 |
| SW1 to PC1 | Fa0/3 | PC1 Fa0 |
| SW2 to PC-FIN | Fa0/5 | PC-FIN Fa0 |
| SW2 to PC-SALES | Fa0/6 | PC-SALES Fa0 |
| R1-FRONT to SRV1 | Gi0/2 | SRV1 Fa0 |

## What I did

1. Asked every Cisco device who it can see.

```
show cdp neighbors
show cdp neighbors detail
```

Run on R1-FRONT, then on SW1, then on SW2. `detail` is the useful one, because it adds the model and the IOS version, which is what an inventory needs.

2. Wrote the table by hand from the output: device, local port, far end port, model.

3. Noticed what was missing. R1-FRONT has a live link on Gi0/2 to SRV1, but SRV1 never appears in any neighbour list. The reason is that CDP is a Cisco protocol: servers and PCs do not run it. So CDP on its own makes an occupied port look empty, and a port that carries a server has to be documented by hand.

4. Tried LLDP for the non-Cisco side, since it is the vendor-neutral version of the same idea.

```
configure terminal
lldp run
interface gi0/0
 lldp transmit
 lldp receive
 exit
end
show lldp neighbors
```

R1-FRONT accepted the commands and showed `Total entries displayed: 0`. On SW1 and SW2, `lldp run` was accepted but `show lldp` answered `% LLDP is not enabled`. Two separate lessons in one step: LLDP needs both ends enabled, and on the 2960 model in this Packet Tracer build LLDP is not implemented at all, so the neighbour list stays empty no matter what the other end does.

5. Turned CDP off on the ports that face users, and left it on the uplinks.

```
configure terminal
interface range fa0/2-3
 no cdp enable
 exit
end
```

The same on SW2 for Fa0/5-6. The uplinks stay enabled, because the inventory is built from them.

## How I verified it

```
show cdp neighbors
```

R1-FRONT lists SW1 on Gi0/0 and the ISP router on Gi0/1. SW1 lists R1-FRONT on Fa0/24 and SW2 on Fa0/1. SW2 lists SW1 on Fa0/1. Nothing else appears, which matches the table above minus the servers and PCs.

```
show cdp interface fa0/3
show cdp interface fa0/5
```

Both report CDP as disabled on the user ports, while `show cdp neighbors` still returns the uplink neighbours, so CDP was turned off per port, not on the whole device.

## Commands in this lab

| Command | What it does |
|---|---|
| `show cdp neighbors` | lists Cisco neighbours: device name, local port, far end port, model |
| `show cdp neighbors detail` | the same plus IP address, platform and IOS version |
| `show cdp interface fa0/3` | shows whether CDP is running on one port and its timers |
| `no cdp enable` | turns CDP off on a single interface, under that interface |
| `no cdp run` | turns CDP off on the whole device, global command |
| `lldp run` | enables LLDP globally |
| `lldp transmit` / `lldp receive` | enables LLDP send and receive on one interface |
| `show lldp` | shows whether LLDP is active on the device |
| `show lldp neighbors` | lists LLDP neighbours, the vendor-neutral equivalent of CDP |

## What this means in a real company

The inventory is the first thing anyone asks for during an incident or a change, and it has to exist before the incident, not during it. CDP gives you the Cisco half of it for free, but the servers, the printers, the access points from another vendor and the PCs will never appear, so the document is always a mix of what the network reported and what a person wrote down. Turning CDP off on user ports is the other half of the same idea: a port where anyone can plug in a switch should not announce your model and IOS version to that switch.
