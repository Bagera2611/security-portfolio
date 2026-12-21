# Bank Lab 01: Office router management over SSH

**Date:** 2026-12-20
**Platform:** Cisco Packet Tracer
**Scenario:** a bank branch with one subnet and one router.

## Goal
Build the branch network, then make the router manageable remotely without exposing it.

## Topology
- R1 (hostname R1-GIZA), Gi0/0 = 192.168.10.1/24
- PC1 on 192.168.10.0/24, gateway 192.168.10.1

## What I did
1. Cabled R1 to PC1 and addressed both ends.
2. Verified connectivity: ping from PC1 to 192.168.10.1, 4/4 replies, 0% loss.
3. Set the hostname R1-GIZA and ip domain-name delta.local.
4. Generated an RSA key pair, 2048 bits.
5. Enforced SSHv2 only with ip ssh version 2.
6. Created a local admin account.
7. Locked the vty lines to SSH: transport input ssh and login local.
8. Saved with write, then verified.

## Key commands

```
enable
configure terminal
hostname R1-GIZA
ip domain-name delta.local
crypto key generate rsa
ip ssh version 2
username admin privilege 15 secret <password>
line vty 0 4
 transport input ssh
 login local
end
write
```

## Verification
- `show ip ssh` returns: SSH Enabled - version 2.0
- SSH login from PC1 with the local account succeeded
- `show running-config | begin line vty` shows login local and transport input ssh

## Problems I hit
1. I typed the username line while in privileged EXEC (#) instead of config mode, and the router rejected it with `% Invalid input`. Fix: run `configure terminal` first.
2. I answered the `copy running-config startup-config` destination prompt with a show command, so the save aborted with an nvram error. Fix: use `write` from privileged EXEC.

## Why a company needs this
A branch router is managed over the network, not with a console cable. Telnet sends the password in clear text, so anyone on that LAN can capture it. SSH with a local account and a strong key is the minimum hardening for any managed device.
