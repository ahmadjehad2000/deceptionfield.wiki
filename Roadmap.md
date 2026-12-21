# Roadmap

This page lists what is next for Deceptionfield. Everything described in the rest of this wiki is available today; the items here are plans. Signed, published images with a one-line install (0.2.2) and Windows file-open detection (0.2.2) have shipped. 0.2.4rc1 added protocol decoys, breadcrumbs, decoy hosts on every OS and IPv6, name poisoning detection, file tokens, web app traps, research capture, payload fetching, source enrichment, insights, custom detections, playbook packs, packet capture, fingerprint resistance, decoy replies by a self-hosted model, settings in the console, a second factor for every account, reachable tokens with Caddy or a Cloudflare Tunnel, backups and install health, macOS file-open detection, automatic agent updates, health history and notices, emailed reports, pull-only feeds, Microsoft Sentinel, session replay, campaigns, and high-availability and scale guidance. 0.2.4rc2 fixed everything found in 0.2.4rc1 and added no feature. The [changelog](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md) lists every release, and [Troubleshooting](Troubleshooting#before-024) says what is left before 0.2.4.

## What's next

| Area | Plan |
|---|---|
| Design partners | Deployments with MSSPs and MSPs on real client environments, with their feedback shaping the next releases. If you run a managed security service and want to take part, [open an issue](https://github.com/ahmadjehad2000/deceptionfield/issues/new) |
| MCP | The newest MCP protocol revision, alongside `2025-11-25` and `2025-06-18`; see [API and MCP](API-and-MCP) |
| AI | AI-assisted decoy planning, ranking a client's decoy plan for its environment |
| Reports | Reports per site. Today the PDF is per client, downloaded or emailed |
| Destinations | A native SMS destination. Today a `webhook` destination reaches an SMS gateway |
| Coverage | Protocol decoys, decoy hosts, the poison watch and web app traps in the coverage score. Today they are shown but not scored |
| Detections | Importing Sigma rules whose log sources map to decoy events |
| Packet capture | Capture on the Docker sensor |
| SDK packages | The web app trap middleware on PyPI and npm, and terms that suit embedding it in a client's application |
| Assurance | An independent security audit. Today CI scanning and fuzzing run on every push and the [threat model](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/threat-model.md) is our own |

## Have a request

Open an issue in the repository: <https://github.com/ahmadjehad2000/deceptionfield/issues>. For a vulnerability, report it privately as described in [Security Model](Security-Model).

## See also

- [Home](Home)
- [Getting Started](Getting-Started)
- Repository docs: [roadmap.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/roadmap.md)
