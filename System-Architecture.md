# System Architecture

This page covers what runs on the host: every service in `deploy/compose.yaml`, the Docker networks and which of them have a route out, how data flows from a decoy to a notice, and where state lives.

## Overview

Deceptionfield has a manager and one or more sensors or agents. They share nothing but an authenticated HTTP API, so sensors and agents can sit on a different network from the manager. All state is in PostgreSQL. Only the worker services send anything outbound.

```mermaid
flowchart LR
  subgraph Clients["Client environments"]
    AG[Go agent<br>decoy files and listeners]
    RS[Docker sensor]
    TK[Canary tokens and<br>AI-agent lures]
    DC[Domain controller<br>AD forwarder]
  end
  subgraph Host["Your host (Docker Compose)"]
    IN[ingress<br>nginx on 127.0.0.1]
    MG[manager<br>console, API, MCP, rules]
    PG[(postgres)]
    SE[sensor]
    CW[cowrie<br>optional]
    WK[worker]
    IW[intel-worker<br>optional]
    AW[ai-worker<br>optional]
    CL[cloud-worker<br>optional]
    DN[canary-dns<br>optional]
  end
  AG -- wire API --> IN
  RS -- wire API --> IN
  TK -- HTTP hits --> IN
  DC -- signed events --> IN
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
  WK -- notices, records --> OUT[Chat, email, paging,<br>SIEM, PSA]
  IW --> TX[TAXII]
  AW --> AIP[AI provider]
  CL -- read-only polls --> PRV[AWS, Azure, GCP logs]
```

## Services

Every service in `deploy/compose.yaml`. Services with a profile are not started unless you name the profile.

| Service | Purpose | Networks | Profile |
|---|---|---|---|
| `postgres` | PostgreSQL 16. Holds all state, in the `database` volume. Its password comes from the Compose secret `db` (the file `manager/pg.pass`) | `database` | |
| `manager` | The Django application, served by Waitress: console, REST API, MCP server, wire API for sensors and agents, canary listener, rules and incidents. Mounts `manager/` read-only at `/config` | `database`, `wire` | |
| `worker` | Delivers observation records and incident notices to destinations, tracks each delivery, renders monthly reports and measures usage. Mounts `manager/` read-only and `out/` at `/out` | `database`, `egress` | |
| `sensor` | The Python sensor: serves the decoy references of the bundled site and records each interaction. Mounts `sensor/` | `wire`, `emulation` | |
| `ingress` | nginx in front of the manager and sensor ports. Publishes `127.0.0.1:${DF_MANAGER_PORT:-19720}` to port 18720 and `127.0.0.1:${DF_SENSOR_PORT:-19721}` to port 18721 | `entry`, `wire` | |
| `intel-worker` | Builds and sends STIX bundles over TAXII | `database`, `egress` | `intelligence` |
| `ai-worker` | Generates the incident summaries people ask for and renders the monthly reports that carry an AI narrative. The only process that calls an AI provider | `database`, `egress` | `ai` |
| `cloud-worker` | Polls the `[cloud.*]` connectors, read-only, once a minute, for uses of honey credentials and accounts | `database`, `egress` | `cloud` |
| `canary-dns` | A small authoritative UDP responder for DNS canary tokens. Listens on 5353 in the container; published on `${DF_CANARY_DNS_PUBLISH:-127.0.0.1:5353}`. Read-only file system, no capabilities, `no-new-privileges` | `database`, `dns` | `dns` |
| `cowrie` | The SSH decoy (Cowrie). The sensor relays SSH to it. Read-only file system, no capabilities, `no-new-privileges`, logging off | `emulation` | `ssh` |

The manager, the workers, the sensor and `canary-dns` all run the same application image (`${DF_IMAGE}:${DF_VERSION}`) with a different command. The manager and sensor containers run as an unprivileged user (uid 10001).

Restart policy: `unless-stopped` for the default services, `ai-worker` and `cloud-worker`. `canary-dns` restarts on failure at most 5 times, so a missing zone stops it instead of looping.

## Networks

| Network | Internal | Joined by | Purpose |
|---|---|---|---|
| `database` | yes | `postgres`, `manager`, `worker`, `intel-worker`, `ai-worker`, `cloud-worker`, `canary-dns` | Database access |
| `wire` | yes | `manager`, `sensor`, `ingress` | The ingress reaches the manager and the sensor; the sensor reaches the manager |
| `emulation` | yes | `sensor`, `cowrie` | The sensor relays SSH to Cowrie |
| `entry` | no | `ingress` | Lets the ingress publish its ports on `127.0.0.1` |
| `egress` | no | `worker`, `intel-worker`, `ai-worker`, `cloud-worker` | A route out for the workers. Nothing listens on it |
| `dns` | no | `canary-dns` | Lets `canary-dns` publish its UDP port. Docker cannot publish a port from an internal network. No other service joins it |

**Which services have a route out.** Only the workers, through `egress`: they send to the destinations and providers the host configuration approves. The manager, the database and the sensor are on internal networks only and have no route out. `canary-dns` is on a non-internal network so that its port can be published; its isolation comes from the code, which only answers on its socket and opens no outbound connection other than to the database.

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

### Optional flows

- `ai-worker` picks up requested summaries and the reports of opted-in clients, calls the organization's AI provider, and stores the result.
- `cloud-worker` reads each connector's provider log for the client's honey identifiers and records hits.
- `intel-worker` exports STIX bundles over TAXII.

## Components outside the host

| Component | Runs on | Talks to the manager over |
|---|---|---|
| Go agent (`deceptionfield-agent`) | Client endpoints: Windows, Linux, macOS | The wire API, after enrolling at `POST /wire/enroll/`. It syncs every 5 seconds |
| Remote Docker sensor | A client's Docker host | The same wire API, with the key from its deployment kit |
| AD forwarder | Each domain controller, as a scheduled task | `POST /t/<ident>/event`, signed with the token's key |

All of these need to reach the manager at `public_url`. The default install listens on `127.0.0.1` only; put your own TLS reverse proxy in front of it to expose it.

## Where state lives

| Location | Holds |
|---|---|
| The `database` volume | Everything: organization, clients, sites, users and grants, sensors, placements and their revisions, observations, findings, incidents, deliveries, destinations (options and profile names, never secrets), tokens, reports (the PDFs included), usage days, the audit log |
| `$DF_HOME/manager/` | `manager.toml`, the signing secret (`manager.key`), the database password (`pg.pass`) and every secret file a profile or connector names |
| `$DF_HOME/sensor/` | `sensor.toml`, the sensor key (`sensor.key`) and the sensor's spool (`events.sqlite3`) |
| `$DF_HOME/out/` | The worker's output directory, for example an `ndjson` destination's file |
| `$DF_HOME/.env`, `compose.yaml`, `ingress.conf`, `cowrie.cfg`, `userdb.txt` | The Compose environment and files |
| `$DF_HOME/.installed` | The marker that stops the installer from running again |

`manager/`, `sensor/` and `out/` belong to uid 10001 with directories mode 0700 and files 0600.

## Design rules worth knowing

- **Explicit states.** Deliveries, PSA tickets, reports, enrolment tokens, incidents and summaries each have a fixed set of states and one table of legal moves.
- **Health is derived, not stored.** Sensor, decoy, surface and delivery health are worked out on request.
- **Workers are separate so that slow outside services never delay a delivery.** The AI and cloud workers each run in their own process for that reason.
- **Not found, never forbidden,** for anything a user cannot see.

## See also

- [Configuration Reference](Configuration-Reference)
- [Operations Runbook](Operations-Runbook)
- [Security Model](Security-Model)
- [Command-Line Reference](Command-Line-Reference)
- Repository docs: [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md)
