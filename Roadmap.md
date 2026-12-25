# Roadmap

This page lists what is next for Deceptionfield. Everything described in the rest of this wiki is available today, in 0.2.5-hotfix; the items here are plans.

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
