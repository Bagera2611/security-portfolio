# Lab 4 - Severe slowness on the second-floor switch

- **Date:** 2026-12-10
- **Track:** CCNA - Layer 1 and Layer 2
- **Level:** Beginner
- **Estimated time:** 25-30 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 4

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
Smart Soft has a switch on the second floor, and staff complain the network is very slow on specific machines while the rest are fine. The problem is not the server and not the internet. The job is to find the cause at the interface level, fix it, and prove the errors stopped.

## Topology
```
PC-FIN    → SW2 Fa0/5
PC-SALES  → SW2 Fa0/6
SW2 Fa0/1 → SW1
```

## Addressing and status table
| Device | Interface | Note |
|---|---|---|
| SW2 | Fa0/1 | Uplink to SW1 |
| SW2 | Fa0/5 | PC-FIN, speed and duplex auto |
| SW2 | Fa0/6 | PC-SALES, hard-set to 100/half |
| PC-SALES | Fa0 | 192.168.20.11 /24 |

## Quick review before you start
1. From Lab 1: turn Telnet off on VTY and allow SSH only with `login local`.
2. From Lab 3: copy the running-config to TFTP 10.10.1.50 as `rev-run.txt`.

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Looked at every port's status, speed and duplex, and identified the port under suspicion.
2. Looked at the error counters on the suspect port and on the uplink (late collisions / CRC / collisions).
3. Fixed the speed and duplex mismatch on the port.
4. Ran `clear counters`, waited a minute, looked at the counters again and confirmed they were not climbing.
5. Confirmed no port was in err-disabled state on the switch.

## Commands
```cisco
! on SW2
enable
show interfaces status
show interfaces fa0/6
show interfaces counters errors
configure terminal
interface fa0/6
 speed 100
 duplex full
 exit
end
clear counters
show interfaces fa0/6
show interfaces status err-disabled
```

```cisco
! quick review on the router
line vty 0 4
 login local
 transport input ssh
copy running-config tftp:
 10.10.1.50
 rev-run.txt
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show interfaces status` → Fa0/6 at speed 100 and duplex full after the fix.
- `show interfaces fa0/6` → no late collisions climbing after `clear counters`.
- `show interfaces status err-disabled` → comes back empty.

> **TODO:** Add screenshots of the counters before and after the fix, and one line explaining the difference.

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
- A duplex mismatch shows up as late collisions and FCS errors, and it slows both directions.
- The right fix is auto/auto on both ends, or setting both ends manually to the same value, not one auto and one fixed.
