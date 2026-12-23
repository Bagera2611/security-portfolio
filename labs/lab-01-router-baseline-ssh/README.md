# Lab 1 - Provisioning a new office router and handing it over hardened (SSH)

- **Date:** 2017-12-20
- **Track:** CCNA - IOS fundamentals and access hardening (Device Hardening & SSH)
- **Level:** Beginner
- **Time:** about two hours of actual work (4:02 - 5:58 PM), final verification at 6:56
- **Tool:** Cisco Packet Tracer
- **Source:** 100 CCNA Labs bank, Section A (device fundamentals and setup), Lab 1

> **How to read this file:** the "Bank solution steps" section is written from the bank itself. It is the reference solution, not a record of what I did. The sections after it (the commands I typed, the verification, the problems) are what actually happened in my session, and the difference between the two is stated explicitly.

## Scenario in one line

Delta Contracting opened an office in Giza, and the router arrived from the warehouse still on factory defaults (no configuration on it). The job was to set it up and hand it over ready and secure, meaning it can be managed from the network itself without anyone opening a console cable on it.

## Topology I built

```
PC1 (192.168.10.10/24)
   |
  Fa0/1
  SW1 (2960)
  Fa0/2
   |
  R1-GIZA (2911)
  Gi0/0 = 192.168.10.1/24
```

All cabling is Copper Straight-Through: PC1 Fa0 to SW1 Fa0/1, and SW1 Fa0/2 to R1 Gi0/0.

## Addressing table

| Device | Interface | Address |
|---|---|---|
| R1-GIZA | Gi0/0 | 192.168.10.1 / 255.255.255.0 |
| PC1 | Fa0 | 192.168.10.10 / 255.255.255.0, gateway 192.168.10.1 |
| SW1 | Fa0/1 and Fa0/2 | Layer 2 switch, no configuration |

## Bank solution steps (reference solution, not my work)

> This is the solution written in the bank itself. What I did is in the sections after it, and there are two important differences listed under the table.

1. Name the router, set an enable secret and a console password.
2. An `admin` user at privilege 15, a domain name, a 1024-bit RSA key, and SSH version 2 only.
3. Block Telnet on the five VTY lines, with `login local` and `exec-timeout 5 0`.
4. A warning banner that access is for authorized users only.
5. SSH login from PC1 as admin, then save the configuration.

**Difference one:** the bank asks for a 1024-bit key; I chose 2048.

**Difference two (missing from mine):** the bank also asks for an enable secret, a console password, a banner and `exec-timeout` on the VTY lines. I did **not** do those four in this session, so they are listed here as the bank's steps and not as my work.

## Commands I typed

```cisco
! On PC1: Desktop -> IP Configuration -> Static
IP Address:      192.168.10.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.10.1

! On R1-GIZA
enable
configure terminal
interface gi0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit
end
write

configure terminal
hostname R1-GIZA
ip domain-name delta.local
crypto key gen rsa
 2048
ip ssh version 2
username admin privilege 15 secret <password>
line vty 0 4
 transport input ssh
 login local
 exit
end
write

! Verification
show ip ssh
show running-config | begin line vty
```

## Verification I saw

- From PC1: `ping 192.168.10.1` -> 4 replies out of 4, 0% loss.
- `show ip ssh` -> `SSH Enabled - version 2.0`
- From PC1: `ssh -l admin 192.168.10.1` -> asked for the password, and I landed on `R1-GIZA#` as admin.
- `show running-config | begin line vty` -> under `line vty 0 4`, both `login local` and `transport input ssh` are there.
- `write` -> `[OK]`, configuration saved.

> **Note:** put screenshots of `show ip ssh`, of the SSH login from PC1, and of `show running-config | begin line vty` in a `screenshots/` folder next to this file.

## Problems that actually happened

**1) The gateway on the PC was missing a digit.** I typed `19.168.10.1` instead of `192.168.10.1`, so the leading 2 was missing from the first octet. The address and the subnet mask were correct, so the fault was in one field only. I fixed it myself in IP Configuration.

**2) The key generation command in its full form did not work.** `crypto key generate rsa` was not accepted in my version, and the abbreviation `crypto key gen rsa` is what went through. The router completed the rest of the word itself and named the key `R1-GIZA.delta.local`. IOS accepts abbreviations as long as they are not ambiguous with another command.

**3) I typed the user command while sitting at `R1-GIZA#`.** That is privileged EXEC, not configuration mode, so the router answered `% Invalid input`. Fix: `configure terminal` first, then the command at `R1-GIZA(config)#`.

**4) I broke the save.** I ran `copy running-config startup-config`, and at the `Destination filename` prompt I typed `show ip ssh` instead of pressing Enter, so the router tried to save into a file with that strange name and returned an error. Fix: `write` from privileged EXEC, which is the same save in one word.

**5) Telnet does not exist in my Packet Tracer version.** When I tried `telnet 192.168.10.1` from PC1 it returned `Invalid Command`, which means the command itself is not on the PC, not that Telnet is open. So the proof that Telnet is refused came from the configuration (`transport input ssh` under the VTY lines), not from the PC.

**What I learned:** the router tells you which mode you are in on the prompt line itself. `#` means EXEC mode, `(config)#` means configuration mode. All four problems above came from typing before reading the line in front of me.

## Why a company needs this

A branch router is managed over the network, not with a console cable. If Telnet stays on, the password crosses the network in clear text and anyone on that LAN can capture it. SSH with a strong key, a local account and `transport input ssh` removes that whole path at the first step, and that is the minimum for any network device more than one person logs into. Saving is not a nicety either: without `write`, any restart puts the device back where it was.

## Notes and common mistakes

- `crypto key generate rsa` before `ip domain-name` is refused, because the router uses the hostname and domain when it names the key.
- If you leave `transport input all`, Telnet stays open too, not SSH only.
- `login local` with no user configured locks the door on yourself.
- A 512-bit key (the old default) is not acceptable in real work; 1024 is the bank's minimum, and 2048 is what is actually used.
- `copy running-config startup-config` asks for a filename; anything you type other than Enter becomes that filename.

## Glossary

| Term | Meaning |
|---|---|
| vty lines | The virtual lines a remote session arrives on (Telnet or SSH), not the console |
| privileged EXEC | EXEC mode, the `#` prompt, where show commands and saves live |
| config mode | Configuration mode, the `(config)#` prompt; configuration commands only work inside it |
| RSA key | The encryption key the router uses to set up a secure SSH session |
| modulus | The key length in bits; the longer it is, the harder it is to break |
| login local | The device checks the username and password against its own local account list, not an external server |
| banner motd | The message shown to anyone who connects, used as a legal warning |
| exec-timeout | How long a session can sit idle before the device closes it |
| running-config | The live configuration in RAM, lost on restart |
| startup-config | The saved configuration in NVRAM, the one restored after a reload |
