# Lab 8 - The internal server is not answering staff

- **Date:** 2026-12-12
- **Track:** CCNA - connectivity troubleshooting
- **Level:** Beginner
- **Estimated time:** 20-25 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 8

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
An insurance company: staff on 192.168.10.0/24 cannot reach the application server 192.168.50.10, even though the server is running and the cable is connected. The job is to pin down the break point with commands, fix it, and explain the TTL result.

## Topology
```
PC1  →  SW1  →  R1 Gi0/0 | R1 Gi0/1 → SRV1
```

## Addressing table
| Device | Interface | Address / note |
|---|---|---|
| PC1 | Fa0 | 192.168.10.10 /24, gateway 192.168.10.1 |
| R1 | Gi0/0 | 192.168.10.1 /24 |
| R1 | Gi0/1 | 192.168.50.1 /24 |
| SRV1 | Fa0 | 192.168.50.10 /24, no gateway set |

## Quick review before you start
1. From Lab 7: create Loopback0 at 10.255.255.1/32.
2. From Lab 4: which command shows the interface error counters in one shot? (Answer: `show interfaces counters errors`)

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. From PC1 pinged 192.168.10.1 and then 192.168.50.10, and recorded the difference.
2. Ran `tracert 192.168.50.10` from PC1, and interpreted the result.
3. From the router pinged 192.168.50.10, and worked out whether the problem was the router or the server.
4. Checked `arp -a` on PC1 and `show ip arp` on the router, and compared them.
5. Fixed the cause of the problem, repeated the ping, and recorded the TTL that came back and explained it.

## Commands
```cisco
! on the router
enable
show ip interface brief
show ip route
show ip arp
ping 192.168.50.10
```

```text
! from PC1
ping 192.168.10.1
ping 192.168.50.10
tracert 192.168.50.10
arp -a
```

```text
! SRV1 server settings
IP Address      : 192.168.50.10
Subnet Mask     : 255.255.255.0
Default Gateway : 192.168.50.1
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `ping 192.168.50.10` from PC1 succeeds after the fix.
- `tracert` from PC1 shows one hop (the router) and then the destination.
- `show ip arp` on the router has the server's MAC.
- The TTL that comes back is 126 or 127, meaning it crossed one router (the original TTL is 128 on Windows).

> **TODO:** Add screenshots of the ping and tracert before the fix and after it.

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
- The router could reach the server (a ping from the router succeeded) but the server could not send the reply back to another network, because it had no default gateway.
- TTL one less = one router in the path.
