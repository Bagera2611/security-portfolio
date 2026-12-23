# Lab 3 - Backing up and restoring a bank branch configuration over TFTP

- **Date:** 2026-12-23
- **Track:** CCNA - configuration backup and restore (Configuration Backup & Restore)
- **Level:** Beginner
- **Time:** about 35 minutes of actual work (3:13 - 3:47 PM)
- **Tool:** Cisco Packet Tracer
- **Source:** 100 CCNA Labs bank, Section A (device fundamentals and setup), Lab 3

> **How to read this file:** the "Bank solution steps" section is written from the bank itself. It is the reference solution, not a record of what I did. The sections after it (the commands I typed, the verification, the problems) are what actually happened in my session, and the difference between the two is stated explicitly.

## Scenario in one line

A bank branch in Mohandessin. The router was running fine, but nobody had a copy of its configuration. The network manager wanted a backup on a TFTP server before any maintenance, proof that a restore actually works, and the configuration register confirmed.

## Topology I built

This is the merged Lab 3 + Lab 4 network, built in one file:

```
R1-FRONT (Gi0/0 10.10.1.1/24)
   |
  Fa0/24
  SW1 (2960 core)
  Fa0/2            Fa0/1
   |                 |
TFTP-SRV           SW2 (2960 floor)
(10.10.1.50/24)     Fa0/5   Fa0/6
                      |       |
                   PC-FIN  PC-SALES
```

The two PCs belong to the duplex half of the merged lab and were placed but not addressed in this session. The backup work only involved R1-FRONT, SW1 and TFTP-SRV.

## Addressing table

| Device | Interface | Address |
|---|---|---|
| R1-FRONT | Gi0/0 | 10.10.1.1 / 255.255.255.0 |
| TFTP-SRV | Fa0 | 10.10.1.50 / 255.255.255.0, gateway 10.10.1.1 |
| SW1 | Fa0/1, Fa0/2, Fa0/24 | Layer 2 switch, no configuration |
| SW2 | Fa0/1, Fa0/5, Fa0/6 | Layer 2 switch, no configuration |

## Bank solution steps (reference solution, not my work)

> This is the solution written in the bank itself. What I actually did is in the sections after it, and there is one real difference: the bank names the startup-config file `R1-FRONT-start.txt`, while I accepted the default name at the prompt, so the file on my server is `R1-FRONT-confg`.

1. Copy the running-config to the TFTP server as `R1-FRONT-run.txt`.
2. Copy the startup-config as `R1-FRONT-start.txt`.
3. Change the router hostname to `TEMP-TEST` as a test.
4. Restore the startup-config from the server.
5. Confirm the configuration register is 0x2102 and find the IOS image name in flash.
6. Save after the restore and confirm the hostname came back.

## Commands I typed

```cisco
! 1) Base configuration of the router
enable
configure terminal
hostname R1-FRONT
interface gi0/0
 ip address 10.10.1.1 255.255.255.0
 no shutdown
 exit
end
write memory

! 2) Backup of the running configuration
copy running-config tftp:
 10.10.1.50
 R1-FRONT-run.txt

! 3) Backup of the saved configuration (accepted the default name with Enter)
copy startup-config tftp:
 10.10.1.50
 [Enter]                  -> R1-FRONT-confg

! 4) Deliberate rename, as a test
configure terminal
hostname TEMP-TEST
end

! 5) Restore, single line, no prompts
copy tftp://10.10.1.50/R1-FRONT-confg startup-config

! 6) Reload without saving
reload
 System configuration has been modified. Save? [yes/no]: no
 Proceed with reload? [confirm] [Enter]

! 7) Verification
show run | include hostname
show version | include register
```

## Verification I saw

- Restore: `Accessing tftp://10.10.1.50/R1-FRONT-confg...`, then `[OK - 625 bytes]` and `625 bytes copied in 0 secs`.
- After the reload the prompt came back as `R1-FRONT>` on its own, without me touching the hostname.
- `show run | include hostname` returned `hostname R1-FRONT`.
- `show version | include register` returned `Configuration register is 0x2102`.
- On the server, the TFTP file list showed both files: `R1-FRONT-confg` and `R1-FRONT-run.txt`.

> **Note:** screenshots for the restore, for `show version | include register`, and for the TFTP server file list belong in a `screenshots/` folder next to this file.

## Problems that actually happened

The first attempt at `copy startup-config tftp:` failed with `Cannot resolve domain name`. Packet Tracer had echoed the three prompt answers I pasted in as a block and tried to resolve one of them as a hostname. The same thing happened again on the restore.

**Fix:** answer one line at a time, or use the full single-line form:

```
copy tftp://10.10.1.50/R1-FRONT-confg startup-config
```

Typed by hand, not pasted.

**What I learned:** for commands that ask one question at a time, answer one line at a time, or use the full form in a single line. And the default name at a prompt is accepted with Enter, not by typing a name from my head.

## Why a company needs this

The first thing done before any maintenance or upgrade on a live router is a backup of its configuration. If the router dies, the configuration is wiped, or the hardware is replaced, the file restores it in minutes instead of rebuilding the network by hand. And a restore alone is not enough: it has to be proven, which is what the reload plus the hostname and register check does.

## Notes and common mistakes

- `copy tftp: startup-config` changes only the saved configuration, not the running one, so a `reload` is needed afterwards.
- At the reload, answering `yes` to `Save?` writes TEMP-TEST over the file you just restored.
- If the register becomes `0x2142` the router boots empty and never reads the startup-config.
- The default filename at the prompt is what gets saved on the server, and if you change it you have to remember it at restore time.

## Glossary

| Term | Meaning |
|---|---|
| running-config | The live configuration in RAM, lost on restart |
| startup-config | The saved configuration in NVRAM, the one restored after a reload |
| TFTP | A simple file transfer protocol; the server acts as the store you upload to and pull from |
| config register | A number that tells the router how to boot; 0x2102 means boot from flash and read the saved configuration |
| reload | A restart without pulling the power |
| NVRAM | Memory that survives a power loss; it holds the startup-config |
