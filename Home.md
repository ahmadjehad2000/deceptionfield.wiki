# Deceptionfield wiki

Deceptionfield is an open-source, self-hosted deception platform. You plant decoys that nobody has a reason to touch (documents on the network, files on endpoints, fake servers of the services intruders move through, credentials that lead to them, canary links, documents and DNS names, honey cloud credentials and directory accounts, lures for AI agents), and when one is touched you get one incident that says what happened, how bad it is and what to do. It runs on your own host with Docker Compose: a Django manager, a React console, a Go agent and PostgreSQL.

This wiki describes **0.2.5-hotfix** (tag `v0.2.5-hotfix`, image `ghcr.io/ahmadjehad2000/deceptionfield:0.2.5-hotfix`). It limits what a manager, an admin account or a backup in the wrong hands can do, and mends four things in 0.2.5. No known defect is open; eleven checks still need systems we do not have: see [Not yet verified on real systems](Troubleshooting#not-yet-verified-on-real-systems).

## Who it is for

- **Managed security service providers (MSSPs)** that look after many clients: organization, clients and sites, roles at each level, per-client routing, quotas, an audit log, a client portal, monthly reports and a usage export.
- **A single organization** or small security team: the same product in `single` mode, with one client.
- **Homelabs and researchers**: `DF_PROFILE=research` adds the SSH honeypot, and research capture keeps whole sessions to replay.

## Why Deceptionfield

- **High-signal alerts by design.** Nobody has a legitimate reason to touch a decoy, so every touch is worth a look. Each one arrives as a single incident with a severity, MITRE ATT&CK techniques and a playbook that says what to do.
- **Catches lateral movement.** 30 protocol decoys (SSH, SMB, Remote Desktop, LDAP, SQL Server, databases, Kubernetes, printers, medical systems, AI model servers and more), breadcrumbs that lead to them, decoy hosts on the LAN and name poisoning detection.
- **One console for every surface.** Network and protocol decoys, endpoint decoy files, canary links, documents and DNS names, honey cloud credentials, honey directory accounts and lures for AI agents all feed the same incident pipeline. Everything is set up in the console, settings included.
- **Built for service providers.** Tenancy, roles, per-client routing, PSA ticketing, monthly reports, a client portal and usage metering are in the core, not add-ons.
- **Open and self-hosted.** The source is open under AGPL-3.0, the data stays on your host, and output uses standard formats: OCSF events and MITRE ATT&CK technique ids.
- **Made to integrate.** A REST API and an MCP server give your tools and AI clients access to incidents, coverage and response actions, under the same roles as the console.

## New in 0.2.5-hotfix

| Feature | Where |
|---|---|
| Agents take an update only when it is signed with a key kept offline, and only a later release; a few machines first, the rest a day later | [Security Model](Security-Model#a-manager-in-the-wrong-hands) |
| Limits in the agent on what a manager can write on a machine | [Security Model](Security-Model#a-manager-in-the-wrong-hands) |
| The network decoys run in a process without rights on the host | [Security Model](Security-Model#on-endpoints) |
| A second admin approves dangerous actions; encrypted backups; the console only from your own addresses, apart from the public paths; the audit log in your SIEM | [Security Model](Security-Model#one-account-one-backup) |
| What to do when a manager is taken over | [the plan](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/compromise.md) |
| A repeat of a bait file belongs to its reader, and a second reader is named; the map says when nothing was looked up; country data by hand; an address for canary links per client | [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#025-hotfix) |
| Upgrading from 0.2.5 | [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#025-to-025-hotfix) |

## New in 0.2.5

| Feature | Where |
|---|---|
| **A full site never refuses a hit**: it forgets old ones, the least important first, and says so. Keep hits for a number of days, for each site | [Organization, Clients and Sites](Organization-Clients-and-Sites#quotas) |
| **Check reach**: the client's agents try each other's decoys, so you know which machine could touch which | [Monitoring and Client Portal](Monitoring-and-Client-Portal#check-reach) |
| *Last touched* for every decoy, kept through restarts and clean-ups; *Decoys up* in place of *Protected* | [Monitoring and Client Portal](Monitoring-and-Client-Portal#surface-states-and-the-coverage-map) |
| A bait secret and a bait bucket on Google Cloud: the alert names the account that read it | [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires#bait-secret-and-bait-bucket) |
| The web decoy over HTTPS in the agent, with its own certificate or yours | [Decoys and Canary Tokens](Decoys-and-Canary-Tokens#network-decoys) |
| A password planted at one client recognised at another, for a decoy on the internet; names kept apart | [Lateral Movement and Research](Lateral-Movement-and-Research#breadcrumbs) |
| `enroll-token`: a script enrols agents without a console account | [Command-Line Reference](Command-Line-Reference) |
| Upgrading from 0.2.4 | [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#024-to-025) |

## New in 0.2.4

What 0.2.4 added over 0.2.3.

| Feature | Where |
|---|---|
| Settings for everything in the console; a `manager.toml` value pins a key | [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance), [Configuration Reference](Configuration-Reference#settings-in-the-console) |
| A second factor (authenticator app or passkey) for every local account; settings change only after a recent second factor; slowed password guessing | [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#a-second-factor-for-everyone) |
| The older server-rendered pages are now **Operations** in the console; old addresses redirect | [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#the-older-pages-are-gone) |
| A setup wizard, client onboarding in three steps, and **Finish setting up** | [Getting Started](Getting-Started) |
| Assignment, notes, expected sources, reopening by hand and ATT&CK names on incidents | [Incidents and Response](Incidents-and-Response#working-incidents-in-the-console) |
| Caddy with automatic HTTPS, Cloudflare Tunnel and a reachability self-test | [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#reachable-tokens), [Operations Runbook](Operations-Runbook#make-the-manager-reachable) |
| Daily backups, restore on a new host, install health and a diagnostics bundle | [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#scheduled-backups) |
| Agent automatic updates with rollback, health history and notices, emailed reports | [Deploying Agents and Sensors](Deploying-Agents-and-Sensors#automatic-updates), [Monitoring and Client Portal](Monitoring-and-Client-Portal#health-history-and-health-notices), [Reports and Usage](Reports-and-Usage#email) |
| 30 protocol decoys, breadcrumbs and profile edits, SMB uploads, decoy hosts on Windows, macOS and IPv6, name poisoning detection | [Lateral Movement and Research](Lateral-Movement-and-Research) |
| macOS decoy-file opens with `eslogger` | [Deploying Agents and Sensors](Deploying-Agents-and-Sensors#endpoint-mode-and-decoy-files) |
| File tokens, an email address token and web app traps | [Decoys and Canary Tokens](Decoys-and-Canary-Tokens#canary-tokens) |
| Research capture, payload fetching through Tor, session replay | [Lateral Movement and Research](Lateral-Movement-and-Research#research-capture), [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns#session-replay) |
| Personas, the fingerprint suite and tarpits; decoy replies by a self-hosted model, through the `ai-worker` on Compose | [Lateral Movement and Research](Lateral-Movement-and-Research#harder-to-recognise-as-decoys), [AI Summaries](AI-Summaries#decoy-replies) |
| Source enrichment, the source view and insights | [Investigation and Insights](Investigation-and-Insights) |
| Custom detections in YAML and playbook packs | [Detections and Playbooks](Detections-and-Playbooks) |
| Agent health and opt-in packet capture | [Packet Capture](Packet-Capture) |
| Pull-only blocklists, MISP, Suricata and Prometheus feeds; Microsoft Sentinel; campaigns | [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns) |
| CI scanning and fuzzing, a threat model, high availability and scale guidance with a load test | [Security Model](Security-Model#supply-chain-and-assurance), [System Architecture](System-Architecture#scale-and-high-availability) |
| One agent as several servers, bait on chosen agents and accounts, an SSH decoy in the agent | [Lateral Movement and Research](Lateral-Movement-and-Research#several-servers-on-one-agent), [Breadcrumbs](Lateral-Movement-and-Research#breadcrumbs) |
| The agent's limited Linux service, a private CA, a name of your own | [Deploying Agents and Sensors](Deploying-Agents-and-Sensors#the-linux-service) |
| Records that say who, where and what; health records; Wazuh rules | [Notifications and Integrations](Notifications-and-Integrations#siem-and-ocsf) |
| Upgrading from 0.2.4rc2, 0.2.4rc1 or 0.2.3 | [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#024rc2-to-024), [from rc1](Backup-Restore-and-Upgrades#024rc1-to-024rc2), [from 0.2.3](Backup-Restore-and-Upgrades#023-to-024rc1) |

## Administrator guide

For the person who runs the service day to day, mostly in the console.

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, the setup code, the first administrator and their second factor, the setup wizard, a first client, a first detection, making tokens reachable |
| [Organization, Clients and Sites](Organization-Clients-and-Sites) | The tenancy model, every role, invitations, single sign-on, API tokens, the audit log, quotas and branding |
| [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance) | Settings in the console, second factors, reachable tokens and the self-test, backups and install health, agent updates, health notices, Operations |
| [Deploying Agents and Sensors](Deploying-Agents-and-Sensors) | Agent or Docker sensor, enrolment tokens, per-OS install, RMM deployment, decoy files, the agent page, automatic updates, revoking and retiring |
| [Decoys and Canary Tokens](Decoys-and-Canary-Tokens) | The decoy plan, network and file decoys, URL, DNS, file and email tokens, what a hit records |
| [Lateral Movement and Research](Lateral-Movement-and-Research) | Protocol decoys, breadcrumbs, decoy hosts, name poisoning detection, web app traps, research capture, payloads, fingerprint resistance |
| [Packet Capture](Packet-Capture) | Agent health, and opt-in packet capture with its setup scripts for each OS |
| [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires) | Honey AWS keys, Azure applications, GCP service accounts, Entra users and Active Directory users; connectors |
| [AI-Agent Tripwires](AI-Agent-Tripwires) | Decoy MCP server, honey LLM key, canary documents, decoy agent card |
| [Incidents and Response](Incidents-and-Response) | Findings and incidents, states, severities, the full rule table, playbooks, assignment, notes and expected sources |
| [Investigation and Insights](Investigation-and-Insights) | Source enrichment from open data, one address across every client, the insights dashboard |
| [Detections and Playbooks](Detections-and-Playbooks) | Custom detections in YAML, backtests and CI, playbook packs with safe automation |
| [Notifications and Integrations](Notifications-and-Integrations) | Destinations and profiles, routing, PSA tickets, SIEM, OCSF and Sentinel, delivery states and replay, health notices |
| [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns) | Blocklists, MISP, Suricata and metrics by pull, Microsoft Sentinel, session replay, campaigns |
| [Monitoring and Client Portal](Monitoring-and-Client-Portal) | The dashboard ranking, health states, health history, what a portal user sees |
| [Reports and Usage](Reports-and-Usage) | Monthly PDF reports, emailed reports and the usage export |
| [AI Summaries](AI-Summaries) | The optional AI layer: providers, redaction, opt-in, budget, decoy replies |
| [API and MCP](API-and-MCP) | REST API tokens and scope, pagination, the MCP server and the stdio bridge |

## System guide

For the person who runs the host.

| Page | What it covers |
|---|---|
| [System Architecture](System-Architecture) | Every Compose service and profile, the networks, the data flow, where state lives, scale |
| [Configuration Reference](Configuration-Reference) | Settings in the console, `manager.toml`, `sensor.toml` and `.env`, setting by setting |
| [Command-Line Reference](Command-Line-Reference) | Every `deceptionfield` and `deceptionfield-agent` command |
| [Operations Runbook](Operations-Runbook) | Start and stop, optional services, logs, setup codes, second-factor resets, secrets, reachability, health checks |
| [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades) | Scheduled and manual backups, restore, updating to a new release and the notes for each upgrade |
| [Security Model](Security-Model) | Tenant isolation, sign-in, secrets, the outbound guard, network isolation, research capture, reporting a vulnerability |
| [Troubleshooting](Troubleshooting) | Symptom, cause and fix, and [Not yet verified on real systems](Troubleshooting#not-yet-verified-on-real-systems) |
| [Roadmap](Roadmap) | What is next |

## See also

- The repository: <https://github.com/ahmadjehad2000/deceptionfield>
- The README: <https://github.com/ahmadjehad2000/deceptionfield/blob/main/README.md>
- Releases and what each one changes: <https://github.com/ahmadjehad2000/deceptionfield/releases>, [CHANGELOG.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md)
- How each integration was verified: [verification.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/verification.md)
- The threat model, high availability and scale: [threat-model.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/threat-model.md), [high-availability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/high-availability.md), [scale.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/scale.md)
- AGPL-3.0 for MSSPs: [agpl-for-mssps.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agpl-for-mssps.md); getting help: [SUPPORT.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/SUPPORT.md)
