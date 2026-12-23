# Lab 2 - Hardening a management switch at a food factory

- **Date:** 2026-12-21
- **Track:** CCNA - switch management and access hardening (Switch Management & Hardening)
- **Level:** Beginner
- **Time:** about an hour and a quarter (1:30 - 2:45 PM)
- **Tool:** Cisco Packet Tracer
- **Source:** 100 CCNA Labs bank, Section A (device fundamentals and setup), Lab 2

> **How to read this file:** the "Bank solution steps" section is written from the bank itself. It is the reference solution, not a record of what I did. The sections after it are what actually happened in my session. One item is still open at the end, and it is written as it is.

## Scenario in one line

A food factory has a single switch serving the admin office, with no configuration on it and every port open. The job was to make it manageable from a separate VLAN, close the ports nobody uses, and allow SSH login from the manager's PC only.

## Topology I built

```
PC-ADMIN (192.168.99.10/24)
        |
      Fa0/10
     SW1-MGMT  ---- Fa0/1 ----  R1-REV
   (SVI VLAN 99 = 192.168.99.2/24)   (Gi0/0 = 192.168.99.1/24)
```

Devices: a 2911 router, a 2960-24TT switch, and a PC-PT. All cabling is Straight-Through.

## Addressing table

| Device | Interface | Address |
|---|---|---|
| R1-REV | Gi0/0 | 192.168.99.1 / 255.255.255.0 |
| SW1-MGMT | SVI on VLAN 99 | 192.168.99.2 / 255.255.255.0 |
| PC-ADMIN | Fa0/10 on the switch | 192.168.99.10 / 255.255.255.0, gateway 192.168.99.1 |
| SW1-MGMT | Fa0/1 | Uplink to the router R1-REV |

## Bank solution steps (reference solution, not my work)

> This is the solution written in the bank itself. What I did is in the sections after it.

1. VLAN 99 named `MGMT`, carrying an SVI with 192.168.99.2/24.
2. The switch's default gateway at 192.168.99.1, and the PC-ADMIN port in access mode on VLAN 99.
3. A `netadmin` user at privilege 15, domain `nile.local`, and SSH version 2 only on the VTY lines.
4. Shut every port from Fa0/2 to Fa0/9 and from Fa0/11 to Fa0/24, with a description on each closed port.
5. Test the SSH login from PC-ADMIN, then save.

**Difference:** the bank asks for a 1024-bit key, and I followed 1024 as written (in real work we use 2048, as in Lab 1). The bank writes the user with `secret`, and I ended up with `password` while I was trying to solve the login problem; details are below.

## Commands I typed

```cisco
! 1) The router (a quick review from Lab 1)
enable
configure terminal
hostname R1-REV
enable secret Rev123!
username audit privilege 1 secret Audit123!
interface gi0/0
 ip address 192.168.99.1 255.255.255.0
 no shutdown
 exit
end
write

! 2) PC-ADMIN: Desktop -> IP Configuration -> Static
IP Address:      192.168.99.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.99.1

! 3) The switch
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

! 4) Verification
show vlan brief
show ip interface brief
show interfaces status
show ip ssh
```

## Verification I saw

- From PC-ADMIN: `ping 192.168.99.1` -> 4 replies out of 4, 0% loss.
- `show vlan brief` -> VLAN 99 named MGMT, active, with `Fa0/10` on it and nothing else.
- `show ip interface brief` -> `Vlan99 192.168.99.2 YES manual up up`, and `Fa0/1` up because it is the router uplink, and the rest `administratively down`. (You have to press Space to page through the `--More--` list and reach the Vlan99 line at the bottom.)
- `show interfaces status` -> `Fa0/10 connected 99`, `Fa0/1 connected 1`, and the rest `disabled`.
- `show ip ssh` -> `SSH Enabled - version 2.0`
- From PC-ADMIN: `telnet 192.168.99.2` -> the connection opens and closes immediately without asking for anything, which means Telnet is refused.

> **Note:** put screenshots of `show vlan brief`, `show ip interface brief`, `show interfaces status` and `show ip ssh` in a `screenshots/` folder next to this file.

## Problems that actually happened

**1) I typed `ip address` without being inside the interface.** The first two attempts I wrote the command while sitting at `R1-REV(config)#`, and the router refused it. That command only goes inside `interface`, so once I entered `interface gi0/0` before it, it went through.

**2) A port came back open on its own, and the link dropped at the same moment.** Halfway through the lab, `show interfaces status` showed `Fa0/2` as `notconnect` instead of `disabled`, and at the same time `Fa0/10`, where PC-ADMIN sits, was down with no link at all. So the port that was supposed to be closed had reopened, and the PC cable was disconnected. I shut `Fa0/2` again, fixed the cable, and the link came back and the ping returned to 4 out of 4.

**3) SSH login from PC-ADMIN failed, and it is still open.** The connection reached the switch on port 22 (so the SSH server was running and the VTY lines were set up), but the login itself returned `Login invalid`. I tried, in order: rewriting the password, deleting the user and recreating it with `password` instead of `secret`, a simple password with no symbols, widening to `line vty 0 15`, and regenerating the RSA keys after `crypto key zeroize rsa`. The switch configuration checked out in `show run | include username` and `show run | section line vty`, and the login still never completed.

**What I proved instead of the login:** `show ip ssh` returns `SSH Enabled - version 2.0`, and Telnet from the PC is refused immediately. So the service is running and Telnet is closed, and what is missing is the login test with an account. **This is an open item, and this file does not claim it succeeded.** (`ssh 192.168.99.2` without `-l` is not supported in Packet Tracer; you need `-l`.)

## Why a company needs this

The factory-floor switch is the box every production port plugs into, and its management address is the door to every port on it. Left on VLAN 1, any office or any empty wall port can reach the login screen. One management VLAN, one management port, every unused port shut, and SSH-only access: those four remove the three easiest ways in, which are a live port nobody watches, a Telnet password crossing the network in clear text, and a management address reachable from the whole floor.

## Notes and common mistakes

- A Layer 2 switch does not route, so it takes `ip default-gateway`, not `ip route`.
- Without `switchport mode access` on Fa0/10, the port can stay on VLAN 1.
- The SVI does not come `up` until a port is actually up in that VLAN.
- `show ip interface brief` returns `--More--` when there are many devices; press Space to see the rest of the list.
- `interface range` takes a space before and after the comma in some versions; if the command is refused, write it without spaces or split it into two ranges.

## Glossary

| Term | Meaning |
|---|---|
| VLAN | A logical network inside the same switch; each one is isolated as if it were its own switch |
| MGMT | Short for management, the VLAN the device is managed from |
| SVI | The switch's virtual interface on a given VLAN, and its management address |
| default gateway | The gateway a device sends any traffic for another network to |
| access port | A port for a single device (a PC or a printer), carrying one VLAN only |
| interface range | A command that enters a group of ports at once |
| administratively down | The port is shut by command (`shutdown`), not down on its own |
| notconnect | The port is administratively open but has no device or cable on it |
| login local | Checking the username and password against the account list inside the device itself |
| zeroize | Deleting the device's encryption keys; done before generating new ones |
