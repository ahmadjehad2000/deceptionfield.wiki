# Configuration Reference

This page lists every documented setting: the Compose environment file `.env`, the manager configuration `manager/manager.toml`, the sensor configuration `sensor/sensor.toml`, and how secrets are kept as files.

## Where the files are

| File | Read by | Written by |
|---|---|---|
| `$DF_HOME/.env` | Docker Compose | The installer. Edit it and run `docker compose up -d` in that directory to apply a change |
| `$DF_HOME/manager/manager.toml` | The manager and every worker, at start | `init`. Paths in it are relative to its directory |
| `$DF_HOME/sensor/sensor.toml` | The sensor | `init` |

`manager/`, `sensor/` and `out/` belong to the container user (uid 10001), mode 0700 and 0600. Your own user cannot read or edit them directly: use `sudo` or a root container, as shown in [Operations Runbook](Operations-Runbook).

The manager and the workers read `manager.toml` at start. **Restart the processes that read a setting after you change it.**

When you run the manager outside Compose, set `DECEPTIONFIELD_CONFIG` to the file's path or pass `--config` to the CLI. The 1.x variable `RUSEFIELD_CONFIG` still works as a fallback.

## The `.env` file

| Variable | Default | Meaning |
|---|---|---|
| `DF_HOME` | `$HOME/deceptionfield` | The install directory. Required by the Compose file |
| `DF_IMAGE` | `ghcr.io/deceptionfield/deceptionfield` | Image repository. No image is published there yet: an install from a checkout sets `deceptionfield` |
| `DF_VERSION` | `2.0.0-alpha.0` | Image tag. An install from a checkout sets `dev` |
| `DF_MANAGER_PORT` | `19720` | Host port for the manager, published on `127.0.0.1` |
| `DF_SENSOR_PORT` | `19721` | Host port for the sensor, published on `127.0.0.1` |
| `COMPOSE_PROJECT_NAME` | `deceptionfield` | Compose project name, used for the containers and the database volume |

### Canary token variables

Add these to `.env` when you use canary tokens. The manager reads the first two; `canary-dns` reads the `DF_CANARY_DNS_*` ones.

| Variable | Default | Meaning |
|---|---|---|
| `DF_CANARY_BASE_URL` | unset | The base of URL tokens and AI-agent lures, such as `https://cdn-assets.example.com`. Unset, tokens use `public_url`, else the address the console was opened on. The host must reach the manager, and its host name must be listed in `hosts` |
| `DF_CANARY_DNS_ZONE` | unset | The zone delegated to `canary-dns`, such as `canary.example.com`. Lower-cased, a trailing dot dropped; a hostname of at most 226 characters. Unset: no DNS tokens can be created, and `canary-dns` exits 1 with one line. An invalid value stops the manager at start. The manager and `canary-dns` need the same value |
| `DF_CANARY_DNS_NS` | `ns1.<zone>` | One or two name server names, separated by commas or spaces |
| `DF_CANARY_DNS_HOSTMASTER` | `hostmaster.<zone>` | The SOA's responsible-person name |
| `DF_CANARY_DNS_NS_ADDRESS` | unset | The IPv4 address answered for an in-zone NS host (the glue address) |
| `DF_CANARY_DNS_PUBLISH` | `127.0.0.1:5353` | Compose only: the host address and port published for `canary-dns`. Set it to `<public address>:53` for a delegated zone |
| `DF_CANARY_DNS_BIND` | `0.0.0.0:53` | Where `canary-dns` listens when run outside Compose, `HOST:PORT` or `[V6]:PORT` (`--bind` wins). The Compose service listens on 5353 inside the container |

## `manager.toml`: core settings

```toml
secret_file = "manager.key"
hosts = ["127.0.0.1", "localhost"]   # allowed Host headers
secure_cookies = false               # set true behind HTTPS
[postgres]
name = "deceptionfield"
host = "postgres"
port = 5432
user = "df"
password_file = "pg.pass"
```

| Setting | Meaning |
|---|---|
| `secret_file` | The signing secret. Keep it private and back it up with the database |
| `hosts` | Allowed Host headers. Add every public host name, including the host of `public_url` and of `DF_CANARY_BASE_URL` |
| `secure_cookies` | Set to `true` behind an HTTPS entry point |
| `[postgres]` | `name`, `host`, `port`, `user`, `password_file` |
| `public_url` | Optional, such as `"https://df.example.com"`. The manager address written into deployment kits and agent install commands, the base of canary URLs when `DF_CANARY_BASE_URL` is unset, and what makes the incident link in a notice absolute. Its host name must be listed in `hosts`. Without it, a kit uses the address of the request that made it |
| `sensor_image` | Optional. The container image named in a deployment kit's command. Its default names a registry image that is not published yet, so set it on an install from a checkout if you deploy remote Docker sensors |
| `agent_download_base` | Optional. Makes agent install commands download the binaries from another base URL, for example a mirror. The checksums still come from the manager's `SHA256SUMS`, so the mirror must serve the same bytes |
| `report_font` | Optional. The path of a TrueType font file (`.ttf`), relative to the configuration file's directory, used for monthly reports. Without it reports use the built-in Helvetica, which draws Latin-1 text only. Read by the worker: restart it after a change. A path that cannot be loaded fails every report with `Render failed` |
| `ai_daily_calls` | AI calls each client may make per UTC day. Default 200 |
| `[organization]` | Optional single sign-on: an HTTPS `issuer`, `client_id`, a local `secret_file`, a fixed HTTPS `redirect_uri` ending in `/organization/callback/`, and an `[organization.subjects]` map from provider subject to an existing local username |
| `[peer_lists]` | Optional. Maps a site name to a local newline-delimited IP list used to enrich observations |

## `manager.toml`: install-wide destinations

Each `[destinations.NAME]` exports observation records for **every client**. Use them only for a destination that is meant to see all clients.

```toml
[destinations.archive]
type = "ndjson"
path = "archive.ndjson"

[destinations.siem]
type = "elastic"
url = "https://elastic.example:9200"
index = "deceptionfield"
key_file = "elastic.key"   # optional API key
```

`type` is `ndjson`, `elastic`, `syslog` or `splunk_hec`, with the fields in the profile table below.

## `manager.toml`: destination profiles

Each `[destination_profiles.NAME]` approves one endpoint that people may then use for a destination in the console or the API. They choose the profile by name and never see or change what it holds.

```toml
[destination_profiles.soc-hook]          # organization scope: incident notices of every client
type = "webhook"
url = "https://soc.example.com/hooks/deceptionfield"
secret_file = "soc-hook.secret"

[destination_profiles.example-tickets]   # client scope: only the clients listed
type = "halopsa"
url = "https://example.halopsa.com"
auth_url = "https://example.halopsa.com/auth/token"
client_id = "0f6c0d2e"
client_secret_file = "halo.secret"
clients = ["example"]

[destination_profiles.hq-siem]           # site scope: observation records of the sites listed
type = "syslog"
host = "siem.example.com"
port = 6514
transport = "tls"
sites = ["example-hq"]
```

### Scope

| Profile has | Serves |
|---|---|
| `sites = [...]` | Those sites' record destinations |
| `clients = [...]` | Those clients' notice destinations |
| Neither | Organization notice destinations, and in single mode also any site's record destinations |

### Fields per type

| `type` | Profile fields |
|---|---|
| `webhook` | `url`, `secret_file` |
| `slack` | `url_file` (the incoming-webhook URL) |
| `teams` | `url_file` (the workflow or incoming-webhook URL) |
| `email` | `host`, `port`, `user`, `password_file`, `sender`, optional `ca_file` |
| `pagerduty` | `url` (the Events API v2 enqueue URL), `routing_key_file` |
| `opsgenie` | `url` (the API base, such as `https://api.opsgenie.com`), `key_file` |
| `syslog` | `host`, `port`, `transport` (`tcp`, `tls` or `udp`), optional `ca_file` |
| `splunk_hec` | `url` (the collector's event URL), `token_file` |
| `connectwise` | `url` (the API base, ending `/apis/3.0`), `company_id`, `public_key`, `client_id`, `private_key_file` |
| `autotask` | `url` (the REST base, ending `/V1.0`), `username`, `integration_code`, `secret_file` |
| `halopsa` | `url` (the instance base), `auth_url` (the token endpoint), `client_id`, `client_secret_file` |
| `elastic` | `url`, `index`, optional `key_file`. Records only |
| `ndjson` | `path`. Records only |

Every profile may also set:

| Field | Default | Meaning |
|---|---|---|
| `allow_private` | `false` | Lets the destination resolve to a loopback, RFC 1918, CGNAT or IPv6 unique-local address |
| `allow_http` | `false` | Lets its URL be `http://` |

Rules:

- An unknown field is refused when a destination is saved.
- The manager and the worker read the file at start: restart both after changing a profile.
- A destination keeps the profile's values as they were when it was last saved, so save it again in the console to take up a changed endpoint.
- Removing a profile does not stop a destination that uses it; disable the destination.

The options people set in the console (filter, recipients, board and status fields) are in [Notifications and Integrations](Notifications-and-Integrations).

## `manager.toml`: AI providers

Optional. Each `[ai.<name>]` table is a provider the organization may pick; none is used until someone does.

```toml
ai_daily_calls = 200          # per client per UTC day; this is the default

[ai.hosted]
type = "openai"
model = "your-model"
key_file = "secrets/ai-key"

[ai.local]
type = "ollama"
url = "http://ollama.internal:11434"
model = "your-model"
allow_private = true
allow_http = true
```

| Field | `openai` | `ollama` |
|---|---|---|
| `url` | Default `https://api.openai.com`; any server with `/v1/chat/completions` and a JSON-schema response format | Required |
| `model` | Required | Required |
| `key_file` | Optional | Optional |
| `hosted` | Default `true` | Default `false` |
| `redact` | `false` sends real names; refused together with `hosted = true` | The same |
| `allow_private`, `allow_http` | As for destination profiles | As for destination profiles |

- `<name>` is at most 50 characters, follows the slug rule (lowercase letters, digits and hyphens, starting with a letter) and is not `none`.
- `hosted = true` means someone else runs the provider: its input is always redacted and carries no free-text evidence.
- An unknown field, or a profile that does not validate, makes the profile unavailable; the worker log names the field.
- To change a model, edit `model` and restart the manager, the worker and the `ai-worker`.

See [AI Summaries](AI-Summaries).

## `manager.toml`: cloud connectors

Each `[cloud.NAME]` block is a read-only connector to one client's AWS, Azure or GCP account, polled once a minute by the `cloud-worker`.

| Field | Applies to | Meaning |
|---|---|---|
| `type` | all | `aws`, `azure` or `gcp` |
| `client` | all | The client slug |
| `enabled` | all | `false` switches a connector off without removing it |
| `allow_private`, `allow_http` | all | Off by default; leave them off |
| `access_key_id` | `aws` | The reader's access key id |
| `secret_access_key_file` | `aws` | File holding the reader's secret access key |
| `regions` | `aws` | Every region the account uses, and always `us-east-1` |
| `url` | `aws` | Replaces the CloudTrail address for a VPC endpoint. One region per block when set |
| `tenant` | `azure` | The tenant id |
| `client_id` | `azure` | The reader app registration's id |
| `client_secret_file` | `azure` | File holding its client secret |
| `url`, `auth_url` | `azure` | Replace `https://graph.microsoft.com` and `https://login.microsoftonline.com` for a national cloud |
| `project` | `gcp` | The project id |
| `service_account_file` | `gcp` | File holding the reader service account's JSON key |

- The cloud worker reads a credential file at each poll, so a rotated credential is picked up within a minute. A changed block needs a `cloud-worker` restart.
- A connector's name never moves to another client: change `client` or `type` under the same name and it fails with `Config invalid` until you give it a new name.

The least-privilege policy for each provider is in [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires).

## `sensor.toml`

```toml
manager = "http://manager:18720"
bind = "0.0.0.0"
credential_file = "sensor.key"
spool = "events.sqlite3"
max_events = 20000
```

| Setting | Meaning |
|---|---|
| `manager` | The manager's address. Outside the Compose stack, point it at your manager |
| `bind` | The address the sensor's listeners bind to |
| `credential_file` | The sensor key |
| `spool` | The local SQLite spool. The sensor keeps events there and retries until the manager accepts them |
| `max_events` | Optional. The spool limit |
| `cowrie_host`, `cowrie_port` | For the SSH decoy: `cowrie_host = "cowrie"` and `cowrie_port = 2222` |
| `[renderer]` | Optional: a loopback HTTP `url`, `deadline_ms` and `cost_ceiling = 0`. Lets a placement with `render: true` ask a local service for response text. The application holds no model credentials |

## The agent's `agent.json`

On each endpoint, in the agent's state directory. It holds the manager URL and the bind address, written by `enroll`.

| Key | Meaning |
|---|---|
| `shared_dir` | Where decoy files with location `shared` are placed. There is no enrolment flag for it; while it is unset, `shared` files go to the `documents` folder |

## Workspace file

A YAML file defines a site's sensor, listeners, assets and placements; see `examples/workspace.yaml` and `examples/multiprotocol.yaml` in the repository. Listeners support `http`, `https`, `tcp` and `ssh`. Apply it with `validate`, `plan` and `apply`; see [Command-Line Reference](Command-Line-Reference).

## Secrets as files

A secret is never written in `manager.toml` itself and never stored in the database. It is a file named by a `*_file` field, holding one secret, at a path relative to the configuration file's directory.

| Secret | Field |
|---|---|
| The manager's signing secret | `secret_file` |
| The database password | `[postgres] password_file` (also the Compose secret `db`) |
| A webhook signing secret, an Autotask secret | `secret_file` |
| A Slack or Teams URL | `url_file` |
| An SMTP password | `password_file` |
| A PagerDuty routing key | `routing_key_file` |
| An Opsgenie or Elasticsearch key, an AI provider key | `key_file` |
| A Splunk HEC token | `token_file` |
| A ConnectWise private key | `private_key_file` |
| A HaloPSA or Azure connector client secret | `client_secret_file` |
| An AWS connector secret | `secret_access_key_file` |
| A GCP connector key | `service_account_file` |
| The single sign-on client secret | `[organization] secret_file` |

- The worker reads a destination's secret file each time it sends; the cloud worker reads a credential file at each poll; an AI key is read for each call. So replacing a file's content takes effect without a restart.
- Secrets are never stored in the database, returned by the API, shown in the console, written to the audit log or logged.
- Give the files the same owner and mode as `manager.toml`: uid 10001, mode 0600.

## See also

- [Operations Runbook](Operations-Runbook)
- [System Architecture](System-Architecture)
- [Security Model](Security-Model)
- [Notifications and Integrations](Notifications-and-Integrations)
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [canaries.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/canaries.md)
