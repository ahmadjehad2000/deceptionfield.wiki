# Deploying Agents and Sensors

This page covers how decoys get onto a client's network and endpoints: the Go agent and the Docker sensor, enrolment tokens, installing per operating system, deploying through an RMM, decoy files on endpoints, agent health and automatic updates, and revoking and retiring.

## Agent or Docker sensor

| | Agent (`deceptionfield-agent`) | Docker sensor |
|---|---|---|
| What it is | One static Go binary for Windows, Linux and macOS | The Python sensor, run as a container |
| Network decoys | HTTP documents, TCP banners and the 30 protocol decoys, on any port it can bind | HTTP, HTTPS and TCP, the protocol decoys (through the agent's engine in its image) on ports from 1024, plus SSH relayed to the optional Cowrie decoy |
| Decoy hosts | Yes, as root (Linux, macOS) or administrator (Windows) | No |
| The poison watch (name poisoning detection) | Yes, every agent | No |
| Breadcrumbs and decoy files on the host | Yes (endpoint mode) | No |
| Tarpits, packet capture, automatic updates | Yes | No |
| How it joins | An enrolment token, redeemed once per machine | A deployment kit with `sensor.toml` and `sensor.key` |
| Where it is listed | The client's Agents tab, with version, OS, mode and capabilities | The same tab, under Sensors |

The agent is the recommended choice in the onboarding wizard. The Docker sensor is the only way to serve SSH decoys (Cowrie). An enrolled agent counts as a live sensor. Protocol decoys, decoy hosts and the poison watch are on [Lateral Movement and Research](Lateral-Movement-and-Research).

If the manager has no agent binaries, the Agent choice says so and the Docker sensor stays available. The binaries and their `SHA256SUMS` are in the agent directory of the image, which the Docker build produces.

## Enrolment tokens

An agent joins with an enrolment token. The token starts with `dfe_`; the manager stores only its SHA-256 digest, and it is shown once.

| Kind | Uses | Lifetime | States |
|---|---|---|---|
| `single` | 1 | 1 day | `unused`, then `used` or `revoked` |
| `fleet` | 1 to 1000 (default 100) | 1 to 30 days (default 7) | `unused`, then `active`, then `exhausted`; `revoked` at any time before that |

`expired` is worked out when tokens are listed, for an unused or active token past its expiry.

- Each enrolment takes one use under a row lock, so two machines racing for the last use cannot both enrol.
- The token table on the client's Agents tab shows each token's kind, uses (`3 / 100`) and state, never the token.
- Revoke an unused or active token there when a rollout is done, or as soon as a script may have leaked. Machines already enrolled keep their own credentials; revoking only stops new enrolments.
- Issue and redemption are audited as `enrollment.issue` and `enrollment.redeem`, with the token's id and use count, never the token.

Client admins and organization administrators issue tokens: in the onboarding wizard's Install step, or with `POST /api/v1/clients/{slug}/enrollment-tokens`. A script on the manager's host needs no account: `enroll-token CLIENT SITE --out FILE` (see [Command-Line Reference](Command-Line-Reference)). The token list says who made each one.

## Install one machine from the console

In the onboarding wizard's Install step choose **Agent**, then **Get the install command**. The console issues a single token and shows one command per OS in tabs. The same screen then says when the machine has connected, shows the address to open to test it, and says when that request has arrived. For another machine of the same client, open the wizard again (`/app/clients/SLUG/onboard`).

| OS | Command | Supervisor | Run as |
|---|---|---|---|
| Linux | A `bash` command that reads its script from a quoted heredoc | systemd | root |
| macOS | The same form | launchd | root |
| Windows | A readable PowerShell script for an elevated PowerShell, and a one-line `powershell -EncodedCommand ...` alternative | The `DeceptionfieldAgent` Windows service | Administrator |

What every command does:

1. Checks the state directory first. An already enrolled host prints `already enrolled` and exits 1 without downloading anything.
2. Downloads the binary for the host (amd64 or arm64) from the manager at `/agent/download/<name>`.
3. Checks it against a pinned SHA-256.
4. Enrols, and only then installs the binary and registers the supervisor. A rejected token leaves an existing install untouched.

Notes:

- On Linux and macOS the token is never in a process command line.
- On Windows prefer the script: the one-liner is visible to process auditing. If long URLs would push the one-liner past cmd.exe's 8191-character line limit, the Windows tab shows the script alone and says why.
- Going Back and then forward in the wizard issues a new token; the earlier one stays unused until it expires or is revoked.
- The agent enrols against the public address (**Settings, Reachability**), or the address of the request. Use an `https://` manager URL: over plain `http://` the enrolment token and the sensor credential cross the network in clear text.
- On macOS, grant the agent Full Disk Access for open detection (see below); the install command reminds you.
- **What it starts with** (the line with **Change** on the Install step): the client's plan, nothing (no port opens, no file is written until you aim something at it), or a manifest of its own; and the group its agents join, which bait can be aimed at.
- Set these before the command: `DF_AGENT_BIND` (the one address the decoys listen on), `DF_AGENT_CA_FILE` (a private certificate authority, on Linux and macOS), `DF_AGENT_NAME` (a name of your own for the program, its service and folders), and on Linux `DF_AGENT_PROFILES=1` (bait in users' home folders) or `DF_AGENT_UNCONFINED=1`. See [Install options](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md#install-from-the-console).
- Windows Defender Firewall blocks inbound connections to a new listener by default. Allow inbound TCP on the decoy ports (18721 for the default plan) for `deceptionfield-agent.exe`, or the decoys are never reached.

Enrolment creates a sensor named after the host (lowercased, non-alphanumerics become `-`, at most 50 characters, a numeric suffix on collision) and applies the client's saved plan, which includes an HTTP listener on port 18721.

### Enrol by hand

```sh
DF_ENROLL_TOKEN=dfe_... deceptionfield-agent enroll --manager https://df.example.com [--dir DIR] [--bind ADDR] [--force]
deceptionfield-agent run [--dir DIR]
deceptionfield-agent version
```

Prefer the environment variable `DF_ENROLL_TOKEN` to `--token`: a command-line argument is visible in process lists, shell history and RMM job logs. `enroll` refuses a directory that is already enrolled unless you pass `--force`; with `--force` the old spool is set aside and the old sensor stays active on the manager until you retire it or revoke its credential.

### The Linux service

The agent's systemd service may do what its decoys need and nothing else: four capabilities, a host that is read-only to it but for its own folders and the decoy files, bounded system calls, memory and tasks. `systemd-analyze security` rates it 2.9; before 0.2.4 it ran as root without limits, 9.6.

- **A host enrolled before 0.2.4** updates its program by itself but not its service: run `sudo deceptionfield-agent service install` there once. The agent page's **Service** row shows which hosts still run without limits.
- **Bait in users' home folders** (shell history, SSH configs) needs `service install --profiles`. A host that has such bait already keeps that right.
- `deceptionfield-agent service start`, `stop` and `uninstall` work as on Windows.

See [The Linux service](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md#the-linux-service).

### The Windows service

| Command | Effect |
|---|---|
| `deceptionfield-agent service install [--dir DIR]` | Registers the service, or updates an existing one in place. Needs an elevated prompt |
| `deceptionfield-agent service start` | Starts it and waits up to 30 seconds |
| `deceptionfield-agent service stop` | Stops it and waits up to 30 seconds |
| `deceptionfield-agent service uninstall` | Stops and removes it; an absent service is not an error |

The service runs as LocalSystem with delayed automatic start and recovery actions (restart after 1 minute, three times, then every 5 minutes). Its log lines go to `agent.log` in the state directory, rotated to `agent.log.1` before 10 MiB.

A Windows host enrolled by an earlier agent build that ran from the scheduled task `Deceptionfield Agent` is moved to the service by the current install command or RMM script, without enrolling again: no token use, and the sensor stays the same.

### Where the agent keeps its state

| OS | Directory |
|---|---|
| Linux | `/etc/deceptionfield-agent` |
| macOS | `/Library/Application Support/Deceptionfield/agent` |
| Windows | `%ProgramData%\Deceptionfield\Agent` |

It holds `agent.json`, `credential`, `desired.json` (the cached plan), `spool/`, `update.json` after an automatic update, and, for the Windows service, `agent.log`. On Linux and macOS the directory is mode 0700 and the files 0600. On Windows it has a protected ACL granting `SYSTEM` and `BUILTIN\Administrators` only. The agent never logs the token, the credential or request bytes.

## Deploy with an RMM

In the Install step choose **Your RMM**, then the site, the RMM, the OS, the number of uses and the expiry, and **Get the script**. The console shows the script (copy or download), the token in its own box for RMMs that read it from a variable, and the steps for that RMM. The script embeds the token, so treat the file as a secret.

| RMM | Windows | macOS | Linux | Token from |
|---|---|---|---|---|
| NinjaOne | yes | yes | yes | script variable `dfEnrollToken`, or embedded |
| Datto RMM | yes | yes | yes | site variable `DF_ENROLL_TOKEN`, or embedded |
| Kaseya VSA | yes | yes | yes | managed variable passed as `DF_ENROLL_TOKEN`, or embedded |
| ConnectWise Automate | yes | | | embedded only |
| N-able N-central | yes | | | custom property passed as `DF_ENROLL_TOKEN`, or embedded |
| Microsoft Intune | yes | yes | | embedded only |

The file is named `deceptionfield-<rmm>-<os>.ps1` (Windows) or `.sh` (macOS, Linux).

How the script behaves:

- An already enrolled host prints `already enrolled in <dir>` and exits 0 without downloading anything, because RMMs re-run scripts. On Windows an enrolled host whose service is stopped has it started instead.
- Otherwise it downloads the binary, checks its pinned SHA-256, enrols from a staged copy, then installs the binary and its supervisor.
- A blank or unset RMM variable falls back to the embedded token. The script never prints the token and never puts it on a command line.
- If the RMM starts the 32-bit PowerShell on 64-bit Windows, the script runs itself again in the 64-bit PowerShell from its file.
- Exit 0 means installed or already enrolled. Anything else failed; the last output line starts `deceptionfield-agent install: ` with the reason.

Run it as SYSTEM (Windows) or root (macOS, Linux). Each machine becomes its own sensor, named after the host.

Roll out in stages: run the script on one machine first and read its output in the RMM's job log, then target the fleet.

## Deploy a Docker sensor

In the Install step choose **Docker sensor**. The console generates a deployment kit: `sensor.toml`, `sensor.key` and the command to run on the sensor host.

1. Save both files in a directory named `sensor` and run the command from its parent on the sensor host.
2. Request the try path on port 18721.

- The kit creates the site `<client>-<site>` if the client does not have it, and enrols the sensor `<client>-<site>-net` with one HTTP listener on port 18721.
- The key is returned only once. Generating another kit (`replace`) issues a new key; the old key stops working at once.
- The sensor connects to the public address, or else to the address the request was made on. A remote sensor must be able to reach it. On a default (loopback) install the kit's command runs the sensor with `--network host`, which works only on Linux and only on the manager host.

## Endpoint mode and decoy files

Besides network listeners, the agent places decoy files on the host. It detects changes, renames and deletions on every platform, and opens on Linux, Windows and macOS. It can also plant [breadcrumbs](Lateral-Movement-and-Research#breadcrumbs): credential files and edits in users' profiles that lead to a protocol decoy.

A decoy file is a plan item with a file name, a location and text. Add one in the plan (**Edit the plan** on the client's Decoys tab) with **Add a decoy file**. A plan holds at most 20 items.

| Location | Linux | macOS | Windows |
|---|---|---|---|
| `documents` (Public Documents) | `/srv/share` | `/Users/Shared` | `C:\Users\Public\Documents` |
| `shared` (the shared folder) | `shared_dir` from `agent.json` | `shared_dir` | `shared_dir` |

- `shared_dir` is a key in `agent.json`; there is no enrolment flag for it. While it is unset, `shared` files go to the `documents` folder.
- A configured `shared_dir` is created if missing. The `documents` folder is created only on Linux, and only its last level: the agent makes `/srv/share` when `/srv` exists, so the default plan's files land on a fresh server. On a host without `/srv`, and on any OS whose documents folder is missing, its items fail with the reason `location folder missing`.
- The agent never overwrites a file it did not place. An existing file with the same name makes the item fail with `name in use`.
- File placements go to an agent on its next sync after enrolment, once per sensor. A plan edited afterwards is not pushed to agents that already have placements.

What it detects:

| Event | Rule | How |
|---|---|---|
| A decoy placed for a restricted audience was opened (Linux, Windows and macOS) | `restricted-file-opened` | A watcher reports the open with the actor (user, process, pid). The first open is reported; further opens within a minute are summarised |
| A decoy was modified, renamed or deleted | `decoy-drift` | Every 30 seconds the agent compares each decoy with what it placed, and restores it |

| Capability | Linux | Windows | macOS |
|---|---|---|---|
| `file-decoy` (place, drift check, restore) | yes | yes | yes |
| `file-read-linux` (open detection with fanotify) | needs root | n/a | n/a |
| `file-read-windows` (open detection from the Security log, event 4663) | n/a | needs SYSTEM or Administrator | n/a |
| `file-read-macos` (open detection with Apple's `eslogger`) | n/a | n/a | macOS 13 or later, root and Full Disk Access |

Open detection runs on Linux, on Windows from agent 0.2.2, and on macOS from agent 0.2.4. On macOS the agent runs `eslogger` and reports each open of a decoy with the process, its pid and user. macOS lets it run only with Full Disk Access: grant it to `/usr/local/bin/deceptionfield-agent` in System Settings, Privacy & Security, or push a PPPC profile from your MDM. A decoy reached through another path (a symlink, a hard link) is not matched on macOS.

Without the privilege, or when the host cannot be watched, the agent still places decoys and detects drift, and reports the open watcher as unavailable with a reason, such as `fanotify not permitted (needs root)` on Linux, `audit policy disabled` on Windows, or `needs Full Disk Access for the agent` on macOS. The capability is advertised only while open detection works.

A Windows agent older than 0.2.2 reports no opens: replace its binary with the current one (stop the service, replace `deceptionfield-agent.exe`, start it; the state is kept).

**Scanners on Windows.** Defender and the search indexer read new files in shared folders. Their reads are dropped only when the process is one of the exact Microsoft paths (`SearchIndexer.exe`, `SearchProtocolHost.exe`, `SearchFilterHost.exe` under `%SystemRoot%`; `MsMpEng.exe`, `NisSrv.exe`, `MpDefenderCoreService.exe` under the Windows Defender folders). The same names anywhere else are reported.

**On Windows the agent prepares file auditing.** It adds an audit entry to each decoy file for successful reads (never an inheritable entry on the folder), and enables the File System audit subcategory (success) if it is off, re-enabling it if Group Policy turns it off. It needs `SeSecurityPrivilege` (SYSTEM or an elevated administrator) and uses it only for these calls. It leaves the subcategory enabled when uninstalled; turn it off yourself with `auditpol /set /subcategory:"File System" /success:disable` if you do not want it. The agent's own drift check adds about 2,880 Security-log events per decoy per day, so size the Security log accordingly.

## How an agent behaves

- Every 5 seconds it syncs with the manager, reconciles its listeners to the plan, caches the plan and ships up to 100 events.
- The cached plan is served at start and through manager outages.
- The spool holds 20000 events. Beyond that, new events are dropped and reported as loss.
- A 403 on sync (the credential was revoked) makes it stop all listeners, delete the cached plan and retry every 60 seconds.
- With each sync it also sends its health: uptime, memory, free disk, clock, addresses and capture backend.

## The agent page and its health

Open an agent from the Agents table on a client's page (`/app/clients/SLUG/agents/NAME`):

- **Status** (refreshes every 15 seconds): its problems, failing first (a decoy not serving, low disk, clock skew, a backlog, capture failing, an update rolled back), when it last reported, its OS, version, uptime, memory, free space, clock, events waiting or lost, its addresses, each decoy it serves, packet capture, **Last update**, and a 7-day health strip with the changes.
- **Settings**: its capture level, and packet capture (MSSP admin).
- **Setup**: the packet capture setup script for its OS.

The Agents table shows a problem count beside each agent. See [Packet Capture](Packet-Capture).

## Automatic updates

From 0.2.4 on, an agent older than the one its manager bundles updates itself:

1. It downloads the binary from the manager's `/agent/download/` (or the download mirror in **Settings, Agents**) and checks its SHA-256 against the manager's list.
2. It runs the new binary with `version` and refuses it unless it prints the offered version.
3. It keeps its running binary as `<binary>.previous`, moves the new one into place and restarts.
4. If the new binary does not sync within 5 minutes and 3 starts, it puts the previous one back and reports `rolled-back`; that version is not offered to it again, and its Status tab shows `update-rolled-back`.

Updates are on by default. **Settings, Agents, Update agents automatically** turns them off for every client (`[agents] auto_update = false` pins it), and the client's **Agents** section pauses them for that client. A development build neither offers nor takes an update. The Docker sensor is updated with its image.

## Revoking and retiring

| Action | Where | Effect |
|---|---|---|
| Revoke an enrolment token | Client, Agents tab, token table | Stops new enrolments. Enrolled machines are unaffected |
| Revoke an agent | Client, Agents tab (asks for confirmation) | Replaces its credential so its next sync is refused with 403, and retires the sensor, so it leaves the live Agents table |
| Revoke a sensor over the API | `POST /api/v1/sensors/{name}/revoke` | The same: new credential and retired, in one transaction |
| Retire a sensor on the host | `deceptionfield retire NAME` | The manager sends a null manifest, which stops serving |
| Rotate or revoke a sensor key on the host | `deceptionfield rotate NAME --out FILE`, `deceptionfield revoke NAME` | Credential only; the sensor is not retired |

A retired sensor shows as Retired on the monitoring page and has no decoys.

Agents of 0.2.4 and later update themselves (above). To upgrade an older agent: stop it, replace the binary, start it. State in the directory is kept.

## See also

- [Decoys and Canary Tokens](Decoys-and-Canary-Tokens)
- [Monitoring and Client Portal](Monitoring-and-Client-Portal)
- [Troubleshooting](Troubleshooting)
- [Roadmap](Roadmap)
- Repository docs: [agent.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md), [rmm.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/rmm.md)
