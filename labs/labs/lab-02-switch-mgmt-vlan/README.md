# Lab 2 - Securing a management switch in a food factory

- **Date:** [TODO: real date]
- **Track:** CCNA - switch management
- **Level:** Beginner
- **Estimated time:** 25-30 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 2

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
Nile Foods has one switch serving the admin office, with no configuration on it and every port open. The job is to make it manageable remotely on a separate VLAN, shut the ports nobody uses, and reach it over SSH from the manager's PC.

## Topology
```
R1 (network gateway)  →  SW1  →  PC-ADMIN
```

## Addressing table
| Device | Interface | Address |
|---|---|---|
| R1 | Gi0/0 | 192.168.99.1 /24 |
| SW1 | SVI on VLAN 99 | 192.168.99.2 /24 |
| PC-ADMIN | Fa0/10 on SW1 | 192.168.99.10 /24, gateway 192.168.99.1 |
| SW1 | Fa0/1 | connected to R1 Gi0/0 |

## Quick review before you start (from the earlier labs)
1. From Lab 1: name the router `R1-REV` and set `enable secret Rev123!`.
2. From Lab 1: create user `audit` with privilege 1 and password `Audit123!`.

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Created VLAN 99 named `MGMT`, and put an SVI on it at 192.168.99.2/24.
2. Set the switch's default gateway to 192.168.99.1, and put the PC-ADMIN port on VLAN 99 in access mode.
3. Created user `netadmin` with privilege 15, domain `nile.local`, and SSH version 2 only on VTY.
4. Shut every port from Fa0/2 to Fa0/9 and from Fa0/11 to Fa0/24, and put a description on each shut port.
5. Tested access from PC-ADMIN over SSH, and saved.

## Commands
```cisco
! on SW1
enable
configure terminal
hostname SW1-MGMT
vlan 99
 name MGMT
 exit
interface vlan 99
 ip address 192.168.99.2 255.255.255.0
 no shutdown
 exit
ip default-gateway 192.168.99.1
username netadmin privilege 15 secret Sw1Admin!
ip domain-name nile.local
crypto key generate rsa
 1024
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exit
interface fa0/10
 switchport mode access
 switchport access vlan 99
 exit
interface range fa0/2-9 , fa0/11-24
 description NOT-IN-USE
 shutdown
 exit
end
write memory
```

```cisco
! quick review on the router
hostname R1-REV
enable secret Rev123!
username audit privilege 1 secret Audit123!
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show vlan brief` → VLAN 99 is there with only Fa0/10 on it.
- `show ip interface brief` → `Vlan99 192.168.99.2 up up`.
- `show interfaces status` → the shut ports show `disabled`.
- From PC-ADMIN: `ssh -l netadmin 192.168.99.2` → logs in to the switch.

> **TODO:** Add a screenshot for each verification line in `screenshots/`.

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
- A Layer 2 switch uses `ip default-gateway`, not `ip route`.
- If you forget `switchport mode access` on Fa0/10, the port can stay on VLAN 1.
- The SVI will not come up unless there is a port actually on VLAN 99.
