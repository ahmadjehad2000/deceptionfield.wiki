# Known Limits

This page is an honest list of what deceptionfield 2.0 does not yet do, what has not been verified, and what the project's documents call deferred. Read it before you rely on the product.

## Known failure

- **Open detection on Windows.** Detecting that a process opened a decoy file on Windows (through the Security log) fails its test on a hosted Windows runner. Treat it as not working until this is fixed. Changes and deletions of decoy files are detected, and open detection on Linux passes its tests. See the `agent (windows-latest)` job in the repository's CI.

## Status

deceptionfield 2.0 is a **pre-release**.

- Everything described in this wiki is built and covered by the test suite: about 1,600 Python tests and 260 console tests, run against PostgreSQL and local stand-ins for every outside service.
- The checks that mark each area complete have run in local tests only.
- Design-partner trials, migration of existing 1.x installations rehearsed on a copy, and hardening are planned work before the final 2.0.

## No published release or image

- There are no published images or tagged releases of 2.0 yet. You build the image from a checkout; see [Getting Started](Getting-Started).
- The one-line installer, the registry image name in the defaults, release verification with `deceptionfield-verify-update` and image verification with cosign all apply only once a release is published.
- The default value of `sensor_image` in the manager configuration names a registry image that does not exist yet. Set it if you deploy remote Docker sensors.
- Agent binaries are not code-signed. Unsigned binaries trigger SmartScreen on Windows and Gatekeeper on macOS. The signing jobs exist in the release workflow but have never run.
- The CI and release jobs for the agent have not yet run on GitHub.

## Never run against real vendor services

The request shapes follow the vendors' public documentation. Everything below was tested against local stand-ins only.

| Area | Not run against |
|---|---|
| Notifications | Any vendor's service: no real Slack, Microsoft Teams, PagerDuty, Opsgenie or the others |
| PSA tickets | A real ConnectWise, Autotask or HaloPSA instance |
| Cloud tripwires | A real AWS account, Entra tenant or GCP project. Not exercised: real CloudTrail delivery delays, Graph throttling, the beta sign-in endpoint, GCP audit-log configurations |
| Identity tripwires | A real Active Directory. The PowerShell scripts are generated, parsed and linted; they have never been run against a real domain controller |
| AI summaries | A real AI provider |
| MCP | A real MCP client |
| RMM deployment | Any of the six RMM products. The per-RMM steps were written from the products' documentation |
| DNS canary tokens | A delegated zone, a real resolver chain |
| Link previews | The real link-preview fetchers |

Before you rely on any of these, test it yourself: send a test to each destination, make a harmless call with a honey credential and wait for the finding, run the AD scripts in a lab domain first, try an RMM script on one machine.

## Platforms

| Area | Limit |
|---|---|
| macOS agent | The binaries are cross-compiled and unit tests run on a macOS runner, but no Mac has run an enrolled agent. `launchd` registration never ran. macOS RMM scripts are linted only |
| macOS open detection | Not built. Drift detection only |
| Windows open detection | Not verified end to end with an elevated run |
| Windows service | Installing, starting, stopping and uninstalling the real service, and the move from the older scheduled task, need an administrator and were not run locally |
| Linux open detection | Ran only in WSL as root |
| Manager host | Linux with Docker. A deployment kit on a loopback install uses `--network host`, which works only on Linux and only on the manager host |
| Console | The monitoring pages have not been run in a browser against a live manager |
| Agent | No SSH listener; the Docker sensor is the only way to serve SSH decoys. Registry decoys are not built. No auto-update |

## MCP

- The manager's MCP server speaks protocol revision `2025-11-25` (and accepts `2025-06-18`). A client that speaks only a later revision, without the `initialize` handshake, cannot connect yet.
- Tools only: no resources, prompts or sampling, and no OAuth.
- The `untrusted` key is a mitigation against steering by attacker-chosen text, not a guarantee.
- The rate-limit count is kept in the manager process.

## Deferred or not included

| Area | Not included |
|---|---|
| AI | Ranking a decoy plan with AI: the plan order comes from the template. No chat, no automatic response actions, no fine-tuning |
| Notifications | Microsoft Sentinel; SMS as its own channel; TAXII for notices; reading ticket changes back from a PSA (the sync is one way) |
| The setup wizard's Alerts step | The choice is only stored; it sends nothing |
| Canary tokens | Trusted-proxy support: behind a reverse proxy a URL hit's source is the proxy's address. No per-source rate limit in `canary-dns` |
| Monitoring | No history, no trends and no alert when a health state changes. The thresholds are fixed |
| Reports | No email delivery, no per-site reports, no custom templates. Coverage and fleet figures describe the moment of rendering |
| Usage | Usage from before the worker first ran is not rebuilt |
| Agent | A plan edited after placement is not pushed to agents that already have placements |
| Upgrade | In-place upgrade tooling for whole 1.x installations is planned for the final 2.0 release |

## Upgrade from 1.x

An upgrade path exists and is documented. Treat it as untested on production data, and test on a copy first. Going back to 1.x means restoring the database backup taken before the upgrade. See [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades).

## Operations gaps in the documents

These are not product defects, but the project's documents do not cover them, so this wiki cannot either:

- A step-by-step restore procedure. The documents give the backup commands and one sentence on restoring.
- An upgrade procedure between 2.0 builds.
- Rotating the manager's signing secret or the database password.
- High availability or running more than one manager.
- Sizing guidance.

## Behaviour to be aware of

- **Site and sensor names are unique across the whole install**, so the fact that a name is taken is visible to other clients' administrators. Prefix names with the client slug.
- **Accepting an invitation with a taken username says so**, so anyone holding a valid invitation can test whether a username exists.
- **`[destinations]` in the configuration file are install-wide**: they receive every client's observation records.
- **The outbound guard resolves a name once for the check and again for the request**, so a name that changes its answer between the two is not caught. `elastic` and `ndjson` destinations are not checked.
- **`canary-dns` amplifies**: a reply is roughly 4 times the size of a short query. Rate-limit UDP port 53 in front of it.
- **Canary hits waiting to be recorded are lost** on a hard kill or crash.
- **A PSA ticket note may repeat** after a worker stops mid-delivery.
- **Delivery is at least once.** Receivers should deduplicate.
- **Incident lists can shift while you page**, because their order keys change. Deduplicate on `id`.
- **Delivery health reads the whole delivery table** per request and will slow down with a very large delivery history.
- **Reports with short retention** count only the incidents still stored when they are rendered, and do not say so.
- **A decoy MCP server does not validate the `Origin` header** or the request metadata headers. It answers whoever asks.
- **AI-agent lures detect an agent that acts on what it finds.** They do not detect misuse inside a model, and they are not a guardrail.
- **A hit's source is the socket peer.** An agent that runs in a provider's cloud arrives from the provider's address; a DNS hit's source is a resolver.
- **The Windows agent changes the host's audit setup** and leaves the File System audit subcategory enabled when uninstalled.
- **Some stored identifiers keep the product's former name**, such as the `rusefield.handoff/1` schema.

## See also

- [Home](Home)
- [Troubleshooting](Troubleshooting)
- [Security Model](Security-Model)
- [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades)
- Repository docs: [roadmap.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/roadmap.md), [agent.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md), [rmm.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/rmm.md), [cloud-tripwires.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/cloud-tripwires.md)
