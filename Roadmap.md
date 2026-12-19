# Roadmap

This page lists what is next for Deceptionfield. Everything described in the rest of this wiki is available today; the items here are plans. Signed, published images with a one-line install (0.2.2) and Windows file-open detection (0.2.2) have shipped; the [changelog](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md) lists every release.

## What's next

| Area | Plan |
|---|---|
| Design partners | Deployments with MSSPs and MSPs on real client environments, with their feedback shaping the next releases. If you run a managed security service and want to take part, [open an issue](https://github.com/ahmadjehad2000/deceptionfield/issues/new) |
| Endpoint decoys | File-open detection on macOS. Change, rename and deletion detection are available today on every platform, and open detection on Linux and Windows; see [Deploying Agents and Sensors](Deploying-Agents-and-Sensors) |
| Agent updates | Updating enrolled agents from the manager. Today you replace the binary on the host; see [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#update-an-install) |
| MCP | The newest MCP protocol revision, alongside `2025-11-25` and `2025-06-18`; see [API and MCP](API-and-MCP) |
| AI | AI-assisted decoy planning, ranking a client's decoy plan for its environment. Today the plan comes from the industry template and your edits; see [AI Summaries](AI-Summaries) for what the AI layer does now |
| Monitoring | Health history, trends and alerts when a health state changes. Today health is live and incidents send the notices; see [Monitoring and Client Portal](Monitoring-and-Client-Portal) |
| Reports | Emailing monthly reports, and reports per site. Today the PDF is per client and downloaded from the console; see [Reports and Usage](Reports-and-Usage) |
| Destinations | Native SMS and Microsoft Sentinel destinations. Today a `webhook` destination reaches an SMS gateway or an automation; see [Notifications and Integrations](Notifications-and-Integrations) |
| Operations | High-availability deployment guidance |

## Have a request

Open an issue in the repository: <https://github.com/ahmadjehad2000/deceptionfield/issues>. For a vulnerability, report it privately as described in [Security Model](Security-Model).

## See also

- [Home](Home)
- [Getting Started](Getting-Started)
