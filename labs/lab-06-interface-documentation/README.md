# Lab 06 - Naming every interface and closing the empty ports

**Date:** 2026-12-24  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** R1-FRONT (2911), SW1 (2960), SW2 (2960)  
**Source:** the scenario comes from a CCNA practice bank (lab 6); the run recorded here is my own work on it.

## Scenario

Same office network, still undocumented. After the inventory the management asked for two more things: every interface must carry a name that says where the cable goes, and every port that is not in use must be closed.

The second request is a security one. An open, empty port is a live socket in a locked room: anyone who walks in with a patch cable is inside the network, on the same VLAN as the staff.

## What I did

1. Checked which router interfaces are actually in use before naming anything. All three are: Gi0/0 to SW1, Gi0/1 to the ISP, Gi0/2 to SRV1. So on the router there is nothing to close, only things to name.

2. Named the router interfaces. The name describes the cable, even where the far end is not configured yet.

```
enable
configure terminal
interface gi0/0
 description TO-LAN-SW1
 exit
interface gi0/1
 description TO-ISP
 exit
interface gi0/2
 description TO-SRV1
 exit
end
write memory
```

3. Named the four used ports on SW1 and closed the rest. Used ports are Fa0/24 (router), Fa0/1 (SW2), Fa0/2 (TFTP server), Fa0/3 (PC1). Everything from Fa0/4 to Fa0/23 is empty.

```
enable
configure terminal
hostname SW1
interface fa0/24
 description TO-R1-FRONT-GI0/0
 exit
interface fa0/1
 description TO-SW2-FA0/1
 exit
interface fa0/2
 description TO-TFTP-SRV
 exit
interface fa0/3
 description PC1-USER
 exit
interface range fa0/4-23
 description NOT-IN-USE
 shutdown
 exit
end
write memory
```

4. The same on SW2. Used ports are Fa0/1 (SW1), Fa0/5 (PC-FIN) and Fa0/6 (PC-SALES). Empty ports are Fa0/2 to Fa0/4 and Fa0/7 to Fa0/24.

```
enable
configure terminal
hostname SW2
interface fa0/1
 description TO-SW1-FA0/1
 exit
interface fa0/5
 description PC-FIN-USER
 exit
interface fa0/6
 description PC-SALES-USER
 exit
interface range fa0/2-4
 description NOT-IN-USE
 shutdown
 exit
interface range fa0/7-24
 description NOT-IN-USE
 shutdown
 exit
end
write memory
```

5. Read the descriptions back. `show interfaces description` is not supported on this Packet Tracer build, so the description line was checked inside the per-interface detail output instead, with `show interfaces gi0/0`, `gi0/1` and `gi0/2` on the router.

## How I verified it

On SW1 and SW2:

```
show interfaces status
```

SW1: Fa0/24, Fa0/1, Fa0/2 and Fa0/3 are `connected`, and Fa0/4 to Fa0/23 are `disabled`. SW2: Fa0/1, Fa0/5 and Fa0/6 are `connected`, and Fa0/2 to Fa0/4 plus Fa0/7 to Fa0/24 are `disabled`.

Then I proved I had not closed a port that was carrying traffic, with `ping 10.10.1.1` from TFTP-SRV and `ping 10.10.1.50` from R1-FRONT. Both replied, so the staff network and the server link were still intact after more than forty ports were shut.

## Commands in this lab

| Command | What it does |
|---|---|
| `description TO-SW1-FA0/1` | attaches a text label to an interface, shown in the config and in the interface detail |
| `interface range fa0/4-23` | enters configuration mode for many ports at once |
| `shutdown` | administratively disables the port, so nothing can connect through it |
| `no shutdown` | reopens a port that was closed by mistake |
| `show interfaces status` | shows connected or disabled per port, which is how the closing was confirmed |
| `show interfaces gi0/0` | shows the Description line for one interface |
| `write memory` | saves the running configuration to NVRAM |

## What this means in a real company

A description costs nothing and saves the next person a cable trace: when a technician has to unplug something at 2 a.m., the label is the difference between pulling the right cable and taking a branch offline. Closing the empty ports is the same idea applied to access: a closed port with `NOT-IN-USE` written on it tells anyone reading the switch that it was closed on purpose, not that it is broken and waiting to be "fixed" by the next person who sees a red light.
