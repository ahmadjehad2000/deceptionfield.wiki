# deceptionfield wiki

deceptionfield is an open-source, self-hosted deception platform. You plant decoys that nobody has a reason to touch (documents on the network, files on endpoints, canary links and DNS names, honey cloud credentials and directory accounts, lures for AI agents), and when one is touched you get one incident that says what happened, how bad it is and what to do. It runs on your own host with Docker Compose: a Django manager, a React console, a Go agent and PostgreSQL.

## Who it is for

- **Managed security service providers (MSSPs)** that look after many clients: organization, clients and sites, roles at each level, per-client routing, quotas, an audit log, a client portal, monthly reports and a usage export.
- **A single organization** or small security team: the same product in `single` mode, with one client.

## Status

This is a **2.0 pre-release**. Read [Known Limits](Known-Limits) before you rely on it.

- No release or container image has been published yet. You install by building the image from a checkout; see [Getting Started](Getting-Started).
- Everything described here is built and covered by the test suite, run against PostgreSQL and local stand-ins for every outside service.
- It has not yet been run against real vendor services: no real Slack, PSA, AWS account, Entra tenant, GCP project, domain controller or AI provider.
- The MCP server speaks protocol revision `2025-11-25`.
- An upgrade path from 1.x is documented; treat it as untested on production data.

## Administrator guide

For the person who runs the service day to day, mostly in the console.

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Install from a checkout, the setup code, the first administrator, the setup wizard, a first client and a first detection |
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
| [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades) | The database dump, the state directories, upgrading from 1.x |
| [Security Model](Security-Model) | Tenant isolation, secrets, the outbound guard, network isolation, reporting a vulnerability |
| [Troubleshooting](Troubleshooting) | Symptom, cause and fix |
| [Known Limits](Known-Limits) | What is not tested, not built or deferred |

## See also

- The repository: <https://github.com/ahmadjehad2000/deceptionfield>
- The README: <https://github.com/ahmadjehad2000/deceptionfield/blob/main/README.md>
- The roadmap: <https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/roadmap.md>
