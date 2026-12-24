# Lab 03 - Backing up and restoring a bank branch router configuration

**Date:** CCNA bootcamp, December 2026  
**Track:** CCNA, Cisco Packet Tracer  
**Devices:** R1-FRONT (2911), SW1 (2960), TFTP-SRV  
**Source:** the scenario comes from a CCNA practice bank (lab 3). This write-up records the exercise and the commands, practised during the bootcamp.

## Scenario

A bank branch in Mohandessin. The branch router runs fine and carries the branch traffic every day, but nobody has a copy of its configuration. If the router is replaced, or if a maintenance change goes wrong, the branch is rebuilt from memory.

Before any maintenance window the network manager wants three things: a copy of the configuration on the branch TFTP server, proof that a restore actually works and not just that a file was written, and the configuration register checked so that everyone knows how the router will boot after a power cut.

Topology:

```
R1-FRONT Gi0/0 ---- SW1 ---- TFTP-SRV
```

| Device | Interface | Address |
|---|---|---|
| R1-FRONT | Gi0/0 | 10.10.1.1 /24 |
| TFTP-SRV | Fa0 | 10.10.1.50 /24 |

## What I did

1. Built the baseline configuration on the router, and saved it, so that there is a startup-config worth backing up.

```
enable
configure terminal
hostname R1-FRONT
interface gi0/0
 ip address 10.10.1.1 255.255.255.0
 no shutdown
 exit
end
write memory
```

2. Recorded what is in flash, so the IOS image name is written down with the backup. A configuration restore is useless if the router is later reloaded with a different image.

```
dir flash:
```

3. Checked the configuration register.

```
show version | include register
```

0x2102 means the router boots from flash and loads the startup-config, which is the normal setting for a production router.

4. Copied the running configuration to the TFTP server under the name the manager asked for.

```
copy running-config tftp:
```

The router prompts for the server address and the file name: 10.10.1.50 and `R1-FRONT-run.txt`.

5. Copied the startup configuration as well. The two files answer different questions: the running file is what the router is doing now, the startup file is what it will do after a reload.

```
copy startup-config tftp:
```

Prompts: 10.10.1.50 and `R1-FRONT-start.txt`.

6. Proved the restore, on purpose. Changed the hostname to `TEMP-TEST` so that a restore is visible in one line of output.

```
configure terminal
hostname TEMP-TEST
end
```

7. Restored the saved startup-config from the TFTP server over the startup-config in NVRAM, then reloaded so that the router boots from it.

```
copy tftp: startup-config
```

Prompts: 10.10.1.50 and `R1-FRONT-start.txt`, then confirm the destination.

```
reload
```

8. Saved the restored configuration and confirmed the name came back.

```
write memory
show run | include hostname
```

## How to check it

What each check should show, in the order the lab asks for them:

| Check | Command | Expected |
|---|---|---|
| IOS image is in flash | `dir flash:` | the `.bin` image file is listed with its size |
| Boot setting | `show version \| include register` | Configuration register is 0x2102 |
| Hostname restored | `show run \| include hostname` | hostname R1-FRONT, not TEMP-TEST |
| Backup exists on the server | TFTP-SRV, Services, TFTP | two files listed: R1-FRONT-run.txt and R1-FRONT-start.txt |
| Router still reachable | `ping 10.10.1.50` from R1-FRONT | replies, so the copy did not break the interface |

## Commands in this lab

| Command | What it does |
|---|---|
| `copy running-config tftp:` | copies the live configuration to a TFTP server |
| `copy startup-config tftp:` | copies the saved configuration from NVRAM to a TFTP server |
| `copy tftp: startup-config` | overwrites the saved configuration in NVRAM with a file from the server |
| `copy tftp: running-config` | merges a file from the server into the live configuration, no reload needed |
| `dir flash:` | lists the files in flash, including the IOS image |
| `show version \| include register` | shows the configuration register, 0x2102 on a normal router |
| `show run \| include hostname` | shows one line of the live configuration, used here to prove the restore |
| `write memory` | saves the running configuration to NVRAM |
| `reload` | restarts the router, which is what makes a restored startup-config take effect |

## What this means in a real company

A backup nobody has ever restored is a guess, not a backup. The file on the TFTP server proves only that a copy command worked; the restore is what proves the copy is usable, and the only honest way to know is to change something visible, restore, and watch the change disappear. That is why this lab renames the router to TEMP-TEST first: a restore that cannot be seen to have happened is not evidence. The configuration register and the image name belong in the same record, because a branch router that comes back from a replacement with the right config and the wrong image is still down, and the person rebuilding it at 3 a.m. should not have to guess either value.
