# Lab 7 - Setting up a new office network with three subnets

- **Date:** 2026-12-11 to 2026-12-12
- **Track:** CCNA - addressing plan
- **Level:** Beginner
- **Estimated time:** 25 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 7

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
A new engineering office in Nasr City has one router and a /30 provider link. The job is to spread the addresses across the staff network, the server network and the printer network, and set up the interfaces and a management loopback.

## Topology
```
ISP  →  R1 Gi0/1        Loopback0 (for management)
R1 Gi0/0  →  LAN-SRV
```

## Addressing table
| Device | Interface | Address / note |
|---|---|---|
| R1 | Gi0/0 | 192.168.10.1 /24 - staff |
| R1 | Gi0/1 | 203.0.113.6 /30 - toward the ISP, provider gateway 203.0.113.5 |
| R1 | Loopback0 | 10.255.255.1 /32 |
| SRV1 | Fa0 | 192.168.50.10 /24, gateway 192.168.50.1 |

## Quick review before you start
1. From Lab 6: put the description `TO-LAN-USERS` on Gi0/1 and set its address to 192.168.1.1/24.
2. From Lab 2: which command shows the shut ports in one line? (Answer: `show interfaces status`)

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Set the Gi0/0 address to 192.168.10.1/24 and ran no shutdown on it.
2. Set Gi0/1 to 203.0.113.6/30 and ran no shutdown on it.
3. Created Loopback0 at 10.255.255.1/32 to use for management.
4. Set the server to network 192.168.50.0/24 with gateway 192.168.50.1, and noticed the router is not connected to that network in the topology.
5. Confirmed from the routing table that the connected networks appear.

## Commands
```cisco
enable
configure terminal
interface gi0/0
 description TO-LAN-USERS
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
interface gi0/1
 description TO-ISP
 ip address 203.0.113.6 255.255.255.252
 no shutdown
 exit
interface loopback 0
 description MGMT-LOOPBACK
 ip address 10.255.255.1 255.255.255.255
 exit
end
show ip interface brief
show ip route
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show ip interface brief` → Gi0/0, Gi0/1 and Loopback0 are all up/up.
- `show ip route` → a `C` entry for 192.168.10.0/24, 203.0.113.4/30 and 10.255.255.1/32.
- `ping 10.255.255.1` from the router itself succeeds.

> **TODO:** Add a screenshot of `show ip route`, and write the "what is missing" line of the report yourself.

## What I actually did

> **TODO (fill in these four points yourself, without copying from the solution above):**
>
> 1. **The configuration I typed myself:** [TODO: the commands you typed, and how they differed from the solution]
> 2. **The mistake that happened:** [TODO: what went wrong, and the error message if one appeared]
> 3. **How I fixed it:** [TODO: the command or change that solved it]
> 4. **The verification result I saw:** [TODO: paste the result line that appeared, or add an image in screenshots/]


## Problem I hit

> **TODO (write here in your own words, 3 to 5 lines):** what happened, what the real cause was, and what you learned so it doesn't happen again.

## Lab note (common mistakes)
- The server network 192.168.50.0/24 needs another interface or VLAN on the router, or an extra port; setting up the server alone is not enough.
- A loopback is written /32, meaning 255.255.255.255.
