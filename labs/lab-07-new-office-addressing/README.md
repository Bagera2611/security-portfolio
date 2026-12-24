# Lab 07 - A written addressing plan: ISP link, server network, management address

**Date:** 2026-12-24  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** R1-FRONT (2911), ISP (2911), SRV1, PC-SALES  
**Source:** the scenario comes from a CCNA practice bank (lab 7); the run recorded here is my own work on it.

## Scenario

The project manager wants the addressing plan in writing before the network goes live: a staff network, a separate server network, a link to the service provider, and a management address for the router. Servers must not sit on the staff network, and the outside world plus the server network are what is still missing.

## The plan

| Device | Interface | Address | Note |
|---|---|---|---|
| ISP | Gi0/0 | 203.0.113.2/30 | toward R1-FRONT |
| ISP | Loopback0 | 8.8.8.8/32 | stands in for a public address |
| R1-FRONT | Gi0/1 | 203.0.113.1/30 | toward the ISP |
| R1-FRONT | Gi0/2 | 10.10.50.1/24 | server network gateway |
| R1-FRONT | Loopback0 | 10.255.255.1/32 | management address |
| SRV1 | Fa0 | 10.10.50.10/24 | gateway 10.10.50.1 |
| Staff PCs | Fa0 | 10.10.1.11 to .13 | gateway 10.10.1.1 |
| TFTP-SRV | Fa0 | 10.10.1.50/24 | gateway 10.10.1.1 |

Why these choices:

- The ISP link is a /30 because only two addresses are needed, one at each end. Four addresses minus the network and the broadcast leaves exactly two.
- The servers get their own /24 so that staff broadcasts stop at the router and so that access to the servers can be controlled later by a policy on one interface instead of on every PC.
- The loopback is a virtual interface with no cable behind it. It never goes down when a link fails, which is why it is used as the management address.

## What I did

1. Configured the ISP side of the link, plus a loopback to stand in for a public address.

```
enable
configure terminal
hostname ISP
interface gi0/0
 description TO-R1-FRONT-GI0/1
 ip address 203.0.113.2 255.255.255.252
 no shutdown
 exit
interface loopback 0
 ip address 8.8.8.8 255.255.255.255
 exit
end
write memory
```

2. Configured the router: the ISP-facing interface, the server network, and the management loopback.

```
configure terminal
interface gi0/1
 description TO-ISP
 ip address 203.0.113.1 255.255.255.252
 no shutdown
 exit
interface gi0/2
 description TO-SRV1
 ip address 10.10.50.1 255.255.255.0
 no shutdown
 exit
interface loopback 0
 description MGMT-LOOPBACK
 ip address 10.255.255.1 255.255.255.255
 exit
end
write memory
```

3. Set SRV1 on the server network, from the Packet Tracer desktop: IP 10.10.50.10, mask 255.255.255.0, gateway 10.10.50.1.

4. Added the two routes. A default route on the router sends everything it does not know out to the ISP, and a return route on the ISP sends the private networks back to the router.

```
! on R1-FRONT
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.2
end
write memory
! on ISP
configure terminal
ip route 10.10.0.0 255.255.0.0 203.0.113.1
end
write memory
```

The return route matters as much as the default route. Without it the request leaves the office and the reply is dropped at the provider, which looks exactly like a broken server.

## How I verified it

On R1-FRONT:

```
show ip interface brief
show ip route
```

Gi0/0, Gi0/1, Gi0/2 and Loopback0 are all up and up. The route table shows the gateway of last resort pointing at 203.0.113.2, the three connected networks (10.10.1.0/24 on Gi0/0, 203.0.113.0/30 on Gi0/1, 10.10.50.0/24 on Gi0/2), the two local host routes, and 10.255.255.1/32 on Loopback0. The loopback was configured last and only appeared in the table after that step, which was a reminder that a plan is not in place until the device shows it.

From PC-SALES, across the router:

```
ping 10.10.50.10
ping 8.8.8.8
```

The server replied 4 out of 4 with TTL 127: the server starts its reply at 128 and one router took one off, so the packet crossed exactly one router. The ISP loopback replied 4 out of 4 with TTL 254: router-originated traffic starts at 255 and one router took one off. Two different numbers, both telling me how many hops the reply travelled, which is the cheapest proof that the routing is right and not just that a cable is plugged in.

## Commands in this lab

| Command | What it does |
|---|---|
| `ip address 203.0.113.1 255.255.255.252` | assigns a /30 address to an interface |
| `interface loopback 0` | creates a virtual interface that has no cable and never goes down, with a /32 address on it |
| `no shutdown` | brings an interface up |
| `ip route 0.0.0.0 0.0.0.0 203.0.113.2` | default route: send everything unknown to the ISP |
| `ip route 10.10.0.0 255.255.0.0 203.0.113.1` | static return route for the office networks on the ISP side |
| `show ip interface brief` | interface, address, and up or down in one table |
| `show ip route` | the routing table, with C for connected and S for static |
| `ping` | reachability test, with TTL telling you how far the reply travelled |

## What this means in a real company

An addressing plan is the document everyone else builds on: the firewall rules, the backup jobs and the monitoring all refer to these numbers, so changing them later costs more than writing them down first. Separating the servers from the staff network is what makes it possible to control who reaches them at all, and the loopback is the address you give a monitoring system because it does not care whether Gi0/1 is up. The two routes are the other half of the plan: a network that can leave but cannot be answered is the most common "the internet is down" ticket there is.
