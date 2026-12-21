# System Architecture

This page covers what runs on the host: every service in `deploy/compose.yaml`, the Docker networks and which of them have a route out, how data flows from a decoy to a notice, and where state lives.

## Overview

Deceptionfield has a manager and one or more sensors or agents. They share nothing but an authenticated HTTP API, so sensors and agents can sit on a different network from the manager. All state is in PostgreSQL, apart from the files in a few folders on the host. Only the worker services, and the optional Cloudflare Tunnel, send anything outbound.

```mermaid
flowchart LR
  subgraph Clients["Client environments"]
    AG[Go agent<br>decoy files and listeners]
    RS[Docker sensor]
    TK[Canary tokens and<br>AI-agent lures]
    DC[Domain controller<br>AD forwarder]
  end
  subgraph Pull["Your tools"]
    FW[Firewalls, MISP,<br>Suricata, Prometheus]
  end
  subgraph Host["Your host (Docker Compose)"]
    IN[ingress<br>nginx on 127.0.0.1]
    CD[public entry: caddy,<br>tunnel or your proxy]
    MG[manager<br>console, API, MCP, rules]
    PG[(postgres)]
    SE[sensor]
    CW[cowrie<br>optional]
    WK[worker]
    EW[enrich-worker]
    FT[fetch-worker and tor<br>optional]
    BK[backup]
    IW[intel-worker<br>optional]
    AW[ai-worker<br>optional]
    CL[cloud-worker<br>optional]
    DN[canary-dns<br>optional]
  end
  AG -- wire API --> CD
  RS -- wire API --> CD
  TK -- HTTP hits --> CD
  DC -- signed events --> CD
  CD --> MG
  FW -- pull feeds --> CD
  TK -. DNS lookups .-> DN
  IN --> MG
  IN --> SE
  SE -- batches --> MG
  SE --- CW
  MG --- PG
  WK --- PG
  IW --- PG
  AW --- PG
  CL --- PG
  DN --- PG
  EW --- PG
  FT --- PG
  BK --- PG
  WK -- notices, records --> OUT[Chat, email, paging,<br>SIEM, PSA, Sentinel]
  EW -- open data downloads --> OD[GeoIP, ASN,<br>blocklists]
  FT -- through Tor --> PL[Payload URLs]
  IW --> TX[TAXII]
  AW --> AIP[AI provider]
  CL -- read-only polls --> PRV[AWS, Azure, GCP logs]
```

## Services

Every service in `deploy/compose.yaml`. Services with a profile are not started unless you name the profile.

| Service | Purpose | Networks | Profile |
|---|---|---|---|
| `postgres` | PostgreSQL 16. Holds all state, in the `database` volume. Its password comes from the Compose secret `db` (the file `manager/pg.pass`) | `database` | |
| `manager` | The Django application, served by Waitress: console, REST API, MCP server, wire API for sensors and agents, canary listener, rules and incidents, settings, pull-only feeds. Mounts `manager/` read-only at `/config`, `captures/` for opt-in packet captures, and `samples/` and `backups/` read-only | `database`, `wire`, `public`, `ai` | |
| `worker` | Delivers observation records and incident notices to destinations, tracks each delivery, renders and emails monthly reports, measures usage, runs custom detections and playbook packs, records health history and sends health notices, and runs the reachability self-test. Mounts `manager/` read-only, `out/` at `/out` and `captures/` | `database`, `egress` | |
| `sensor` | The Python sensor: serves the decoy references of the bundled site and records each interaction; protocol decoys run through the agent's engine in the same image. Mounts `sensor/` | `wire`, `emulation` | |
| `ingress` | nginx in front of the manager and sensor ports. Publishes `127.0.0.1:${DF_MANAGER_PORT:-19720}` to port 18720, `127.0.0.1:${DF_SENSOR_PORT:-19721}` to port 18721 and the SSH decoy port on `${DF_SSH_PUBLISH:-127.0.0.1:19722}` | `entry`, `wire` | |
| `enrich-worker` | Downloads open GeoIP, network and blocklist data into `enrich/` and profiles every source address locally; no address is sent anywhere. Read-only file system, no capabilities | `database`, `egress` | |
| `backup` | Runs `backup.sh` on the PostgreSQL image: one archive a day of the database, `manager/` and the bundled sensor's `sensor.key` and `sensor.toml` into `backups/`, and **Back up now**. Mounts `manager/` and `sensor/` read-only | `database` | |
| `caddy` | Automatic HTTPS for `DF_PUBLIC_HOST`: publishes ports 80 and 443 and serves only token paths, agent sync and agent downloads (and the console with `Caddyfile.console`). Fixed address `.2` on `public` | `entry`, `public` | `public` |
| `tunnel` | `cloudflared`: a Cloudflare named tunnel to the manager, with no open port. Fixed address `.3` on `public` | `egress`, `public` | `tunnel` |
| `fetch-worker` | Fetches the payloads research sessions asked for, through Tor only, into `samples/`; keeps them gzipped and unrun. Read-only file system, no capabilities | `database`, `fetch` | `fetch` |
| `tor` | A Tor client built locally from a pinned Alpine, with a SOCKS port on the `fetch` network only. Read-only file system, no capabilities | `fetch`, `egress` | `fetch` |
| `canary-smtp` | Receives mail for email tokens under `DF_CANARY_DNS_ZONE`; keeps the sender and subject, never a body. Listens on 2525, published on `${DF_CANARY_SMTP_PUBLISH:-127.0.0.1:2525}`. Read-only file system, no capabilities | `database`, `smtp` | `email` |
| `intel-worker` | Builds and sends STIX bundles over TAXII | `database`, `egress` | `intelligence` |
| `ai-worker` | Generates the incident summaries people ask for and renders the monthly reports that carry an AI narrative. On Compose it also writes decoy replies for the manager through its relay on the `ai` network. The only process that calls an AI provider | `database`, `egress`, `ai` | `ai` |
| `cloud-worker` | Polls the `[cloud.*]` connectors, read-only, once a minute, for uses of honey credentials and accounts | `database`, `egress` | `cloud` |
| `canary-dns` | A small authoritative UDP responder for DNS canary tokens. Listens on 5353 in the container; published on `${DF_CANARY_DNS_PUBLISH:-127.0.0.1:5353}`. Read-only file system, no capabilities, `no-new-privileges` | `database`, `dns` | `dns` |
| `cowrie` | The SSH decoy (Cowrie), with this install's own host name and versions from `cowrie.env`. The sensor relays SSH to it and reads its log. Read-only file system, no capabilities, `no-new-privileges`, logging off | `emulation` | `ssh` |

The manager, the workers, the sensor, `canary-dns` and `canary-smtp` all run the same application image (`${DF_IMAGE}:${DF_VERSION}`) with a different command. The manager and sensor containers run as an unprivileged user (uid 10001). `postgres` and `backup` use the pinned `postgres:16` image; `ingress`, `caddy`, `tunnel` and `cowrie` use their own pinned images.

The installer writes the profiles it set up to `COMPOSE_PROFILES` in `.env`, so `docker compose up -d` starts them.

Restart policy: `unless-stopped` for the default services and for `ai-worker`, `cloud-worker`, `fetch-worker`, `tor`, `caddy` and `tunnel`. `canary-dns` and `canary-smtp` restart on failure at most 5 times, so a missing zone stops them instead of looping.

## Networks

| Network | Internal | Joined by | Purpose |
|---|---|---|---|
| `database` | yes | `postgres`, `manager`, `worker`, `enrich-worker`, `intel-worker`, `ai-worker`, `cloud-worker`, `fetch-worker`, `backup`, `canary-dns`, `canary-smtp` | Database access |
| `wire` | yes | `manager`, `sensor`, `ingress` | The ingress reaches the manager and the sensor; the sensor reaches the manager |
| `emulation` | yes | `sensor`, `cowrie` | The sensor relays SSH to Cowrie |
| `entry` | no | `ingress`, `caddy` | Lets the ingress publish its ports on `127.0.0.1`, and Caddy its ports 80 and 443 |
| `public` | yes | `manager`, `caddy`, `tunnel` | The manager and its public entry points, in `${DF_PUBLIC_PREFIX:-172.31.250}.0/24`. Caddy (`.2`) and the tunnel (`.3`) have fixed addresses, the trusted proxies built into the manager; every other address is given from `.128` up |
| `egress` | no | `worker`, `enrich-worker`, `intel-worker`, `ai-worker`, `cloud-worker`, `tor`, `tunnel` | A route out. Nothing listens on it |
| `fetch` | yes | `fetch-worker`, `tor` | The fetch worker's only way out is the Tor client |
| `ai` | yes | `manager`, `ai-worker` | The manager asks the ai-worker for decoy replies; nothing else joins it |
| `dns` | no | `canary-dns` | Lets `canary-dns` publish its UDP port. Docker cannot publish a port from an internal network. No other service joins it |
| `smtp` | no | `canary-smtp` | Lets `canary-smtp` publish its port. No other service joins it |

**Which services have a route out.** The workers, through `egress`: they send to the destinations and providers that the profiles in **Settings** or `manager.toml` name, and the enrich worker downloads open data. The fetch worker reaches the internet only through `tor`. The tunnel connects out to Cloudflare. The manager, the database, the backup service and the sensor are on internal networks only and have no route out. `canary-dns` and `canary-smtp` are on non-internal networks so that their ports can be published; their isolation comes from the code, which only answers on its socket and opens no outbound connection other than to the database.

## Data flow

### From a decoy to an incident

1. A visitor touches a decoy: a request to a sensor or agent listener, an open or change of a decoy file, a request to a canary URL on the manager, a DNS lookup answered by `canary-dns`, an event posted by the AD forwarder, or a provider log entry read by `cloud-worker`.
2. A sensor writes the event to a local SQLite spool first and delivers batches to the manager, so a manager outage loses nothing until the spool limit is reached. An agent does the same with its own spool of 20000 events. Canary hits are recorded by a background recorder after the answer has been sent.
3. The manager stores an **observation**. An observation that matches a rule raises a **finding**.
4. The finding joins, reopens or opens an **incident** for its client, site and source.

### From an incident to a notice

1. The change to the incident and the notices it causes are stored in the same transaction, one notice per destination the incident routes to. Nothing is sent by the request itself.
2. The `worker` leases due deliveries (up to 100 per destination per pass), checks each endpoint with the outbound guard, and sends.
3. Each delivery ends `acknowledged`, `written`, `delayed` (retried) or `rejected` (replayable).

### Pulled, never pushed

Blocklists, the MISP feed, Suricata rules and Prometheus metrics are served by the manager at `/api/v1/feeds/` to whoever holds a feed token. Nothing is pushed to a firewall, MISP or a sharing community. See [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns).

### Optional flows

- `ai-worker` picks up requested summaries and the reports of opted-in clients, calls the organization's AI provider, and stores the result.
- `fetch-worker` fetches what an intruder asked a decoy to download, through Tor, and raises `payload-retrieved`.
- `enrich-worker` profiles new source addresses from the data it downloaded; reverse DNS goes through the fetch profile's Tor.
- `backup` writes the daily archive.
- `cloud-worker` reads each connector's provider log for the client's honey identifiers and records hits.
- `intel-worker` exports STIX bundles over TAXII.

## Components outside the host

| Component | Runs on | Talks to the manager over |
|---|---|---|
| Go agent (`deceptionfield-agent`) | Client endpoints: Windows, Linux, macOS | The wire API, after enrolling at `POST /wire/enroll/`. It syncs every 5 seconds, sends its health, uploads packet captures when they are on, and downloads its own updates from `/agent/download/` |
| Web app trap middleware | Your web application (Python or Node) | Signed reports to the manager's public address |
| Firewalls, MISP, Suricata, Prometheus | Your network | `GET /api/v1/feeds/...` with a feed token |
| Remote Docker sensor | A client's Docker host | The same wire API, with the key from its deployment kit |
| AD forwarder | Each domain controller, as a scheduled task | `POST /t/<ident>/event`, signed with the token's key |

All of these need to reach the manager at its public address. The default install listens on `127.0.0.1` only; install with `DF_PUBLIC_HOST` (Caddy) or `DF_TUNNEL=1` (Cloudflare Tunnel), or put your own TLS reverse proxy in front of it. See [Operations Runbook](Operations-Runbook#make-the-manager-reachable).

## Where state lives

| Location | Holds |
|---|---|
| The `database` volume | Everything: organization, clients, sites, users and grants with their second factors, sensors, placements and their revisions, observations, findings, incidents with their notes and assignees, deliveries, destinations (options and profile names), tokens, reports (the PDFs included), usage days, health history, source profiles, custom detections, playbook packs, the settings made in the console (secrets encrypted under `manager.key`), the audit log |
| `$DF_HOME/manager/` | `manager.toml`, the signing secret (`manager.key`), the database password (`pg.pass`) and every secret file a profile or connector in the file names |
| `$DF_HOME/sensor/` | `sensor.toml`, the sensor key (`sensor.key`) and the sensor's spool (`events.sqlite3`) |
| `$DF_HOME/out/` | The worker's output directory, for example an `ndjson` destination's file |
| `$DF_HOME/backups/` | The daily backups and `status.json`. Each archive holds every secret: copy them off the host, encrypted |
| `$DF_HOME/captures/` | Opt-in packet captures, encrypted, kept 14 days by default |
| `$DF_HOME/samples/` | Payloads the fetch worker kept, gzipped, mode 0400, never run |
| `$DF_HOME/enrich/` | The open GeoIP, network and blocklist data. Downloaded again if lost |
| `$DF_HOME/.env`, `compose.yaml`, `ingress.conf`, `backup.sh`, `caddy/`, `cowrie.cfg`, `userdb.txt`, `cowrie-persona.sh`, `cowrie.env` | The Compose environment and files. `.env` holds the tunnel token when there is one, and is then readable by its owner only |
| Docker volumes `caddy-data`, `caddy-config`, `cowrie-log`, `tor-data` | Caddy's certificates, Cowrie's log for the sensor, Tor's state |
| `$DF_HOME/.installed` | The marker that stops the installer from running again |

`manager/`, `sensor/`, `out/`, `samples/`, `enrich/`, `captures/` and `backups/` belong to uid 10001; `manager/`, `sensor/` and `out/` have directories mode 0700 and files 0600.

## Design rules worth knowing

- **Explicit states.** Deliveries, PSA tickets, reports, enrolment tokens, incidents and summaries each have a fixed set of states and one table of legal moves.
- **Health is derived, then remembered.** Sensor, decoy, surface and delivery health are worked out on request. Since 0.2.4 the worker also records each change once a minute, for the health history and health notices.
- **Settings without restarts.** A value set on **Settings** reaches every process within 10 seconds. A value in `manager.toml` wins and is read at start.
- **Workers are separate so that slow outside services never delay a delivery.** The AI, cloud, enrich and fetch workers each run in their own process for that reason, and custom detections run in the worker, never at ingest.
- **Not found, never forbidden,** for anything a user cannot see.

## Scale and high availability

One run of `scripts/loadtest.py` on a 4 vCPU host stored about 300 finding-raising events a second, every one a restricted hit, with no errors; past that the manager queues rather than drops, and agents and sensors spool and retry. These are numbers from one machine, not a guarantee: run the load test on your own hardware before you size a deployment. `loadtest.py prepare --sites N` spreads the test's sensors over N sites: one site takes its events one batch at a time, because admission holds the site's lock, so a single-site run measures one site's ceiling. Two managers behind the ingress on the same 4-core host served without errors but added no throughput, since everything shared the cores: run several managers for availability, and on hosts of their own for capacity. A separate PostgreSQL host, replicas and recovery points are in [high-availability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/high-availability.md); the measurements and sizing guidance in [scale.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/scale.md).

## See also

- [Configuration Reference](Configuration-Reference)
- [Operations Runbook](Operations-Runbook)
- [Security Model](Security-Model)
- [Command-Line Reference](Command-Line-Reference)
- Repository docs: [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [high-availability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/high-availability.md), [scale.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/scale.md), [threat-model.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/threat-model.md)
