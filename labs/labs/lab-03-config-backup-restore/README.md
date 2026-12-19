# Lab 3 - Backing up and restoring a bank branch configuration

- **Date:** [TODO: real date]
- **Track:** CCNA - configuration backup
- **Level:** Beginner
- **Estimated time:** 20-25 minutes
- **Source:** CCNA 100-lab bank, Section A, Lab 3

> **How to read this file:** The sections with the steps and the verification are written from the lab bank itself, so this is the reference solution, not a record of what you did. The section called "What I actually did" is empty and waiting for your own words, and every TODO must be filled in before this file becomes your report.

## The scenario in one line
A bank branch in Mohandessin. The router runs fine but nobody has a copy of its configuration, and the network manager wants a copy on a TFTP server before any maintenance, proof that the restore actually works, and the config register verified.

## Topology
```
R1  →  SW1  →  TFTP-SRV
```

## Addressing table
| Device | Interface | Address |
|---|---|---|
| R1 | Gi0/0 | 10.10.1.1 /24 |
| TFTP-SRV | Fa0 | 10.10.1.50 /24 |

## Quick review before you start
1. From Lab 1: set the domain `rev.local`, a 1024 RSA key, and SSH version 2 only.
2. From Lab 2: on the switch, create VLAN 99 named `MGMT` and an SVI at 192.168.99.2/24.

## Solution steps from the lab bank

> This is the solution written in the lab bank itself (Section Two). It is not a record of what you did; your own record goes in the section after it.

1. Copied the running-config to the TFTP server as `R1-FRONT-run.txt`.
2. Copied the startup-config as `R1-FRONT-start.txt`.
3. Changed the router name to `TEMP-TEST` as a test, then restored the startup-config from the TFTP server.
4. Confirmed the config register was 0x2102, and found the name of the IOS file in flash.
5. Saved the configuration after the restore, and confirmed the name came back the way it was.

## Commands
```cisco
enable
configure terminal
hostname R1-FRONT
interface gi0/0
 ip address 10.10.1.1 255.255.255.0
 no shutdown
 exit
end
write memory
copy running-config tftp:
 10.10.1.50
 R1-FRONT-run.txt
copy startup-config tftp:
 10.10.1.50
 R1-FRONT-start.txt
configure terminal
hostname TEMP-TEST
end
copy tftp: startup-config
 10.10.1.50
 R1-FRONT-start.txt
reload
show version | include register
show flash:
```

## Verification required in the lab

> These are the verification points the lab asks for. Record your own result next to each one.

- `dir` or `show flash:` → shows the bin file.
- `show version | include register` → shows `0x2102`.
- After the restore: `show run | include hostname` → the original name is back.
- On the TFTP server: two files with the required names.

> **TODO:** Add a screenshot of the verification, and one of the file list on the TFTP server.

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
- `copy tftp: startup-config` replaces only the saved configuration, not the running one, so you need `reload`.
- If the register becomes `0x2142` the router comes up empty and does not read the startup-config.
