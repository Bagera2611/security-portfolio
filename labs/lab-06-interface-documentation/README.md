# Lab 6 - Documenting the head-office router interfaces

- **Date:** 2026-12-10
- **Track:** CCNA - interface setup
- **Level:** Beginner
- **Estimated time:** 20 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 6

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
A logistics company has a router at head office with undocumented interfaces, and one of the engineers unplugged the wrong cable during maintenance. The job is to document every interface with a clear description, shut the unused ones, and leave the branch-facing interface temporarily down until the branch is ready.

## Topology
```
Gi0/0 → ISP | Gi0/1 → LAN | Gi0/2 → Branch (temporarily down)
```

## Addressing table
| Device | Interface | Address / note |
|---|---|---|
| R1-HQ | Gi0/0 | 203.0.113.2 /30 - ISP |
| R1-HQ | Gi0/1 | 192.168.1.1 /24 - LAN |
| R1-HQ | Gi0/2 | 10.0.0.1 /30 - branch, shutdown |
| R1-HQ | Gi0/3 | unused, shutdown |

## Quick review before you start
1. From Lab 1: change the console password to `Cons999!` and set `exec-timeout` to two minutes.
2. From Lab 5: enable LLDP on the router and the switch.

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Put a description on every interface naming the device on the other end and the purpose.
2. Set the interface addresses as in the table, and left Gi0/0 and Gi0/1 up.
3. Left Gi0/2 addressed but down with shutdown, and Gi0/3 down with the description `NOT-IN-USE`.
4. Checked the interface summary and confirmed the status and protocol were right for each one.

## Commands
```cisco
enable
configure terminal
interface gi0/0
 description TO-ISP-LINK
 ip address 203.0.113.2 255.255.255.252
 no shutdown
 exit
interface gi0/1
 description TO-LAN-SW1
 ip address 192.168.1.1 255.255.255.0
 no shutdown
 exit
interface gi0/2
 description TO-BRANCH-R2
 ip address 10.0.0.1 255.255.255.252
 shutdown
 exit
interface gi0/3
 description NOT-IN-USE
 shutdown
 exit
end
show ip interface brief
show interfaces description
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show ip interface brief` → Gi0/0 up/up, Gi0/1 up/up, Gi0/2 administratively down.
- `show interfaces description` → the description shows for every interface.
- `show run interface gi0/3` → contains `description` and `shutdown`.

> **TODO:** Add a screenshot of `show ip interface brief` and `show interfaces description`.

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
- An interface without `no shutdown` stays administratively down.
- Forgetting the description is not a functional fault, but it makes maintenance risky, and that is exactly what makes an engineer unplug the wrong cable.
