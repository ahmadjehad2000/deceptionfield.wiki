# Deceptionfield wiki

Deceptionfield is an open-source, self-hosted deception platform. You plant decoys that nobody has a reason to touch (documents on the network, files on endpoints, canary links and DNS names, honey cloud credentials and directory accounts, lures for AI agents), and when one is touched you get one incident that says what happened, how bad it is and what to do. It runs on your own host with Docker Compose: a Django manager, a React console, a Go agent and PostgreSQL.

## Who it is for

- **Managed security service providers (MSSPs)** that look after many clients: organization, clients and sites, roles at each level, per-client routing, quotas, an audit log, a client portal, monthly reports and a usage export.
- **A single organization** or small security team: the same product in `single` mode, with one client.

## Why Deceptionfield

- **High-signal alerts by design.** Nobody has a legitimate reason to touch a decoy, so every touch is worth a look. Each one arrives as a single incident with a severity, MITRE ATT&CK techniques and a playbook that says what to do.
- **One console for every surface.** Network decoys, endpoint decoy files, canary links and DNS names, honey cloud credentials, honey directory accounts and lures for AI agents all feed the same incident pipeline.
- **Built for service providers.** Tenancy, roles, per-client routing, PSA ticketing, monthly reports, a client portal and usage metering are in the core, not add-ons.
- **Open and self-hosted.** The source is open under AGPL-3.0, the data stays on your host, and output uses standard formats: OCSF events and MITRE ATT&CK technique ids.
- **Made to integrate.** A REST API and an MCP server give your tools and AI clients access to incidents, coverage and response actions, under the same roles as the console.

## Administrator guide

For the person who runs the service day to day, mostly in the console.

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install, the setup code, the first administrator, the setup wizard, a first client and a first detection |
| [Organization, Clients and Sites](Organization-Clients-and-Sites) | The tenancy model, every role, invitations, API tokens, the audit log, quotas and branding |
| [Deploying Agents and Sensors](Deploying-Agents-and-Sensors) | Agent or Docker sensor, enrolment tokens, per-OS install, RMM deployment, decoy files, revoking and retiring |
| [Decoys and Canary Tokens](Decoys-and-Canary-Tokens) | The decoy plan, network and file decoys, URL and DNS tokens, what a hit records |
| [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires) | Honey AWS keys, Azure applications, GCP service accounts, Entra users and Active Directory users; connectors |
| [AI-Agent Tripwires](AI-Agent-Tripwires) | Decoy MCP server, honey LLM key, canary documents, decoy agent card |
| [Incidents and Response](Incidents-and-Response) | Findings and incidents, states, severities, the full rule table, playbooks |
| [Notifications and Integrations](Notifications-and-Integrations) | Destinations, routing, PSA tickets, SIEM and OCSF, delivery states and replay |
| [Monitoring and Client Portal](Monitoring-and-Client-Portal) | The dashboard ranking, health states, what a portal user sees |
| [Reports and Usage](Reports-and-Usage) | Monthly PDF reports and the usage export |
| [AI Summaries](AI-Summaries) | The optional AI layer: providers, redaction, opt-in, budget |
| [API and MCP](API-and-MCP) | REST API tokens and scope, pagination, the MCP server and the stdio bridge |

## System guide

For the person who runs the host.

| Page | What it covers |
|---|---|
| [System Architecture](System-Architecture) | Every Compose service, the networks, the data flow |
| [Configuration Reference](Configuration-Reference) | `manager.toml`, `sensor.toml` and `.env`, setting by setting |
| [Command-Line Reference](Command-Line-Reference) | Every `deceptionfield` command |
| [Operations Runbook](Operations-Runbook) | Start and stop, optional services, logs, setup codes, secrets, health checks |
| [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades) | The database dump, the state directories, updating to a new release and the notes for each upgrade |
| [Security Model](Security-Model) | Tenant isolation, secrets, the outbound guard, network isolation, reporting a vulnerability |
| [Troubleshooting](Troubleshooting) | Symptom, cause and fix |
| [Roadmap](Roadmap) | What is next |

## See also

- The repository: <https://github.com/ahmadjehad2000/deceptionfield>
- The README: <https://github.com/ahmadjehad2000/deceptionfield/blob/main/README.md>
- Releases and what each one changes: <https://github.com/ahmadjehad2000/deceptionfield/releases>, [CHANGELOG.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md)
- How each integration was verified: [verification.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/verification.md)
