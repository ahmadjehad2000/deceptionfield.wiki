# Packet Capture

Opt-in packet capture on agents, with agent health. Off by default for every agent. New in 0.2.4: agents need this release's binary to report health or capture.

## Agent health

Every agent from 0.2.4 reports its uptime, memory, free disk, clock, addresses and capture backend with each sync. Open an agent from the agents list on a client's page: **Status** (the default) shows its problems, decoys, queue and figures; **Settings** holds what its decoys keep and packet capture; **Setup** has the packet capture setup script. Problems show in monitoring too: a decoy not serving, low disk, a clock out of step, a backlog, capture failing or dropping packets, an automatic update rolled back. The Status tab also has a 7-day health strip and the changes, and a bad state that lasts 5 minutes sends a health notice; see [Monitoring and Client Portal](Monitoring-and-Client-Portal#health-history-and-health-notices).

## What is captured

With packet capture on, the agent keeps the packets of its own decoy ports in memory, never on disk (pktmon's circular log on Windows without Npcap is the one exception). After each hit it sends the manager only that attacker's conversation with that decoy port, from 30 seconds before to 60 seconds after. Nothing else the host sends or receives is captured.

The manager refuses a capture with any packet not to or from the hit's source, keeps each one encrypted under its secret in `$DF_HOME/captures` for 14 days (**Settings, Capture and research, Packet capture retention**), and enforces a daily limit per agent. Anyone who reads the finding sees that a capture exists. Only an MSSP admin can download it as pcapng or read its transcript (the attacker's and the decoy's bytes reassembled, as hex and text), and both are recorded in the audit log.

## Turning it on

1. On the agent's **Setup** tab, download the script for its OS and run it on the host (root, or Administrator/SYSTEM). It checks what capture needs and ends with `deceptionfield-agent capture check`. Exit 0 is ready, 1 not ready, 2 no agent.
2. On **Settings**, an MSSP admin turns **Packet capture** on and can change the window, memory ring and daily limit.
3. Check **Status**: the capture should say `capturing`.

| OS | Backend | Needs |
|---|---|---|
| Linux | AF_PACKET | root; nothing to install |
| macOS | BPF devices | root; `--raise-bpf 256` adds devices until restart |
| Windows | Npcap, else pktmon | Npcap installed by a person, or Windows 10 2004+ / Server 2022 for pktmon |

**Npcap's free licence** allows a person to install it, on a limited number of systems, and forbids silent installs and redistribution. Deceptionfield never bundles or installs it for you: the Windows script, run at the console with `-InstallNpcap`, opens the official installer for you to click through. From an RMM, use Npcap OEM or let the agent use pktmon.

Not included: packet capture on the Docker sensor, and capture of anything but decoy traffic. See [Packet capture](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/packet-capture.md).

## See also

- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
- [Lateral Movement and Research](Lateral-Movement-and-Research)
- [Security Model](Security-Model)
