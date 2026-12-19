# Lab 1 - Setting up a new office router and handing it over secured

- **Date:** [TODO: real date]
- **Track:** CCNA - IOS fundamentals
- **Level:** Beginner
- **Estimated time:** 25-30 minutes
- **Source:** CCNA 100-lab bank, Section A (basics and device setup), Lab 1

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
Delta Contracting opened an office in Giza. The router came out of the store on factory defaults (no configuration on it at all), and the job is to set it up and hand it over ready and secure.

## Topology
```
PC1  →  SW1  →  R1 (Gi0/0)
```

## Addressing table
| Device | Interface | Address |
|---|---|---|
| R1 | Gi0/0 | 192.168.10.1 /24 |
| PC1 | Fa0 | 192.168.10.10 /24, gateway 192.168.10.1 |
| SW1 | Fa0/1 and Fa0/2 | default ports, no configuration |

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Named the router `R1-GIZA`, set a secret enable password and a console password.
2. Created user `admin` with privilege 15, set the domain name `delta.local`, a 1024-bit RSA key, and left SSH version 2 only.
3. Turned Telnet off completely on all five VTY lines and allowed SSH only, with `login local` and `exec-timeout 5 0`.
4. Set a warning banner saying only authorized users may log in.
5. Logged in over SSH from PC1 as admin, and saved the configuration to startup-config.

## Commands
```cisco
enable
configure terminal
hostname R1-GIZA
enable secret Cisco123!
line console 0
 password Cons456!
 login
 exec-timeout 5 0
 exit
username admin privilege 15 secret Admin789!
ip domain-name delta.local
crypto key generate rsa
 1024
ip ssh version 2
line vty 0 4
 login local
 transport input ssh
 exec-timeout 5 0
 exit
banner motd #Authorized access only - Delta Contracting#
interface gi0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `show ip ssh` → must say `SSH Enabled - version 2.0`.
- `show run | section line vty` → no `transport input telnet` and no `all` in it.
- From PC1: `ssh -l admin 192.168.10.1` → asks for the password and logs in to `R1-GIZA#`.
- `show startup-config | include hostname` → the name appears, meaning it was saved.

> **TODO:** Add a screenshot for each verification line in the `screenshots/` folder, and write under each image what it proves.

## What I actually did

> **TODO (fill in these four points yourself, without copying from the solution above):**
>
> 1. **The configuration I typed myself:** [TODO: the commands you typed, and how they differed from the solution]
> 2. **The mistake that happened:** [TODO: what went wrong, and the error message if one appeared]
> 3. **How I fixed it:** [TODO: the command or change that solved it]
> 4. **The verification result I saw:** [TODO: paste the result line that appeared, or add an image in screenshots/]


## Problem I hit

> **TODO (write here in your own words, 3 to 5 lines):** what happened, what the real cause was, and what you learned so it doesn't happen again.
> **TODO (write here yourself, 3 to 5 lines):**
> 1. What was the first thing you did that turned out wrong?
> 2. What error message appeared?
> 3. How did you find the cause?
> 4. Which command fixed it?
> 5. How did you confirm it was fixed?

## Lab note (common mistakes)
- If you run `crypto key generate rsa` before `ip domain-name`, the command is rejected.
- If you leave `transport input all`, Telnet is running too, not SSH only.
- `login local` with no user = you locked the door on yourself.
