# Lab 5 - Taking a device inventory before handing over the documentation

- **Date:** 2026-12-10
- **Track:** CCNA - discovery and documentation
- **Level:** Beginner
- **Estimated time:** 20 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 5

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
An engineering consultancy is taking over an old network from a previous contractor, with no documentation at all. The job is to inventory the devices connected to the router and the switches, turn discovery off on user ports for security, and run LLDP instead of CDP on the interface facing the switches.

## Topology
```
R1  →  SW1  →  SW2  →  PC1
```

## Port table
| Device | Interface | Note |
|---|---|---|
| R1 | Gi0/0 | connected to SW1 Fa0/1 |
| SW1 | Fa0/1 and Fa0/2 | one to R1, one to SW2 |
| SW1 | Fa0/10 | PC1 user port |
| SW2 | Fa0/1 | connected to SW1 Fa0/2 |

## Quick review before you start
1. From Lab 4: set Fa0/6 to speed 100 and duplex full, then clear the counters.
2. From Lab 2: shut ports Fa0/15 to Fa0/20 with the description `NOT-IN-USE`.

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Displayed CDP neighbors in detail from the router and from SW1, and wrote a table: device, local port, remote port, device model.
2. Enabled LLDP on all devices, and had SW1 transmit and receive LLDP on the uplink port.
3. Turned CDP off on the user port Fa0/10 on SW1 only, without turning it off on the rest of the network.
4. Confirmed the neighbors still showed from the router, and that the user port did not show.

## Commands
```cisco
! on the router
enable
show cdp neighbors detail
configure terminal
lldp run
interface gi0/0
 lldp transmit
 lldp receive
 exit
end
```

```cisco
! on SW1
enable
show cdp neighbors detail
configure terminal
lldp run
interface fa0/1
 lldp transmit
 lldp receive
 exit
interface fa0/10
 no cdp enable
 exit
end
show cdp interface fa0/10
show lldp neighbors
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show cdp neighbors detail` from R1 → shows SW1 and its model.
- `show lldp neighbors` on SW1 → shows R1 and SW2.
- `show cdp interface fa0/10` → shows `CDP disabled`.

> **TODO:** Add a screenshot of the neighbors command, and the neighbor table you wrote by hand.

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
- `no cdp run` turns CDP off on the whole device; for a single port the right command is `no cdp enable` under the interface.
- LLDP needs `lldp run` on every device, otherwise it sends nothing.
