# Configuration Reference

This page lists every documented setting: what an MSSP admin sets on **Settings** in the console, the Compose environment file `.env`, the manager configuration `manager/manager.toml`, the sensor configuration `sensor/sensor.toml`, and how secrets are kept.

## Where the files are

| File | Read by | Written by |
|---|---|---|
| `$DF_HOME/.env` | Docker Compose | The installer. Edit it and run `docker compose up -d` in that directory to apply a change |
| `$DF_HOME/manager/manager.toml` | The manager and every worker, at start | `init`. Paths in it are relative to its directory |
| The database (**Settings** in the console) | The manager and every worker, within 10 seconds of a change | MSSP admins, in the console or through `/api/v1/settings` |
| `$DF_HOME/sensor/sensor.toml` | The sensor | `init` |

`manager/`, `sensor/` and `out/` belong to the container user (uid 10001), mode 0700 and 0600. Your own user cannot read or edit them directly: use `sudo` or a root container, as shown in [Operations Runbook](Operations-Runbook).

The manager and the workers read `manager.toml` at start: **restart the processes that read a setting after you change it there.** A change made on **Settings** needs no restart; the few that do (such as turning payload fetching on, which needs the `fetch-worker`) say so.

When you run the manager outside Compose, set `DECEPTIONFIELD_CONFIG` to the file's path or pass `--config` to the CLI.

## Settings in the console

Since 0.2.4, everything the manager reads while it runs can be set by an MSSP admin on **Settings** (`/app/settings`), except `secret_file` and `[postgres]`, which stay on the host. One tab per area:

| Tab | What it holds | `manager.toml` equivalent |
|---|---|---|
| Organization | Known peers per site | `[peer_lists]` |
| Reachability | Public address, allowed host names, secure cookies, trusted proxies, canary link base, the canary DNS zone (read-only), the resolver for the DNS test, and the [self-test](Settings-Sign-in-and-Maintenance#reachable-tokens) | `public_url`, `hosts`, `secure_cookies`, `trusted_proxies`; `DF_CANARY_BASE_URL`, `DF_CANARY_DNS_ZONE` in `.env` |
| Sign-in | Single sign-on (OIDC), and everyone's second factors with **Reset second factor** | `[organization]` |
| Capture and research | What decoys keep (research or standard), research retention, **Record sessions for replay**, packet capture retention and transcript limit | `[capture]`, `[research]` |
| Payload fetching | On or off, egress, Tor address, URLhaus and VirusTotal keys | `[fetch]` |
| Enrichment | On or off, location detail, blocklist feeds, reverse DNS | `[enrich]` |
| AI | AI providers, the provider in use, AI calls per client per day, decoy replies (mode, provider, daily budget) | `[ai.*]`, `ai_daily_calls`, `[replies]` |
| Cloud connectors | The `aws`, `azure` and `gcp` connectors | `[cloud.*]` |
| Destinations | Destination profiles; install-wide destinations (read-only) | `[destination_profiles.*]`; `[destinations.*]` |
| Threat intel | TAXII collections per site, campaign settings, blocklists, feed tokens, MISP and Suricata feed settings, **Never list these addresses** | `[intelligence.*]`, `[feeds]` |
| Reports | The report font (uploaded), the email destination reports are sent through | `report_font` |
| Agents | Agent download mirror, sensor image, **Update agents automatically** | `agent_download_base`, `sensor_image`, `[agents] auto_update` |
| Health and backups | **Look for new versions** (`[updates] check`), backups to keep and the backup hour, health notices (where, the hold, history kept), install health, **Back up now**, **Download diagnostics** | none |

Rules:

- **The file wins.** A value set in `manager.toml` (or an environment variable such as `DF_CANARY_DNS_ZONE`) is shown locked as **Set in manager.toml**. A table in the file, such as `[destination_profiles]` or `[cloud]`, locks the whole section. Remove it from the file, and restart, to manage it in the console.
- Each value says where it comes from: **Set in manager.toml**, **Set here** or **Default**. **Reset** returns a value to its default.
- **Secrets** typed in the console (API keys, client secrets, webhook URLs, CA certificates) are stored encrypted under `secret_file` and never shown again. In a section, a `*_file` field takes the secret's text itself, never a path on the host. A path stored there by 0.2.4rc1 is refused, not read: the destination's deliveries say `A file path entered in the console is not used`. To keep a secret in a file, name the file in `manager.toml`. An NDJSON archive set in the console must write under `exports/`, for example `exports/notices.ndjson`.
- **A change needs a recent second factor**: a console session whose code or passkey was used in the last 15 minutes. The console asks once and saves. An API token can read the settings, and gets 403 `step_up_required` for a change.
- Every change and reset is in the audit log (`setting.change`, `setting.reset`), never with a secret's value. A save that changes nothing is not audited.
- Shown but set only by the deployment: the folders (`pcap_dir`, `samples_dir`, `data_dir`, the backups folder), the canary DNS zone and the install-wide `[destinations]`.

Values set only in the console have no TOML key: the health notice settings, the backup schedule, the email destination for reports, session recording for replay, the campaign settings, and the blocklists and feed tokens.


## The `.env` file

| Variable | Default | Meaning |
|---|---|---|
| `DF_HOME` | `$HOME/deceptionfield` | The install directory. Required by the Compose file |
| `DF_IMAGE` | `ghcr.io/ahmadjehad2000/deceptionfield` | Image repository. An install from a checkout sets `deceptionfield` |
| `DF_VERSION` | the installed release, for example `0.2.5-hotfix` | Image tag. An install from a checkout sets `dev`. Change it to upgrade; see [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#update-an-install) |
| `DF_MANAGER_PORT` | `19720` | Host port for the manager, published on `127.0.0.1` |
| `DF_SENSOR_PORT` | `19721` | Host port for the sensor, published on `127.0.0.1` |
| `COMPOSE_PROJECT_NAME` | `deceptionfield` | Compose project name, used for the containers and the database volume |
| `COMPOSE_PROFILES` | written by the installer | The optional services `docker compose up -d` starts, separated by commas: `fetch` (fetch worker and Tor, by default), `ssh` (Cowrie), `public` (Caddy), `tunnel` (Cloudflare Tunnel), and any you add: `dns`, `email`, `ai` (the `ai-worker`, which writes AI summaries and decoy replies), `cloud`, `intelligence` |

### Entry point and port variables

| Variable | Default | Meaning |
|---|---|---|
| `DF_ENTRY` | empty | `caddy` or `tunnel` when the installer set up a public entry point |
| `DF_PUBLIC_HOST` | empty | The public DNS name Caddy serves, or the tunnel's public hostname |
| `DF_CADDYFILE` | `Caddyfile` | `Caddyfile.console` also serves the console and sign-in pages (`DF_PUBLIC_CONSOLE=1` at install) |
| `DF_TUNNEL_TOKEN` | empty | The Cloudflare named tunnel's token. `.env` is then readable by its owner only |
| `DF_HTTP_PUBLISH`, `DF_HTTPS_PUBLISH` | `80`, `443` | The host ports Caddy publishes, for example behind a load balancer |
| `DF_PUBLIC_PREFIX` | `172.31.250` | The first three parts of the small internal network on which the manager meets Caddy and the tunnel. Change it if `172.31.250.0/29` is taken |
| `DF_SSH_PUBLISH` | `127.0.0.1:19722` | Where the ingress publishes the SSH decoy port. Set `<address>:22` to face a network |
| `DF_CANARY_SMTP_PUBLISH` | `127.0.0.1:2525` | Where `canary-smtp` (profile `email`) is published. Set `<address>:25` for email tokens |

### Canary token variables

Add these to `.env` when you use canary tokens. The manager reads the first two; `canary-dns` reads the `DF_CANARY_DNS_*` ones. `DF_CANARY_BASE_URL` can instead be set as **Canary link base** in **Settings, Reachability**; the zone is set only here, because `canary-dns` and `canary-smtp` read it too.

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

Each of these can also be set in the console, except `secret_file` and `[postgres]`.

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
| `trusted_proxies` | Optional. Addresses of your own proxies in front of the manager: a token hit through one is credited to the right-most `X-Forwarded-For` address, the one the proxy appended; anything to its left stays in the evidence only. On a Compose install the bundled Caddy and tunnel are trusted already (`DF_TRUSTED_PROXIES` in `compose.yaml`); the addresses listed here are added to those, and **Settings, Reachability** shows the whole list in effect |
| `public_url` | Optional, such as `"https://df.example.com"`. The manager address written into deployment kits and agent install commands, the base of canary URLs when `DF_CANARY_BASE_URL` is unset, and what makes the incident link in a notice absolute. Its host name must be listed in `hosts`. Without it, a kit uses the address of the request that made it |
| `sensor_image` | Optional. The container image named in a deployment kit's command; the default is `ghcr.io/ahmadjehad2000/deceptionfield:0.2.5-hotfix`. It must be an image reference. Set it to an image the sensor hosts can pull when you deploy remote Docker sensors |
| `agent_download_base` | Optional. Makes agent install commands download the binaries from another base URL, for example a mirror. The checksums still come from the manager's `SHA256SUMS`, so the mirror must serve the same bytes |
| `report_font` | Optional. The path of a TrueType font file (`.ttf`), relative to the configuration file's directory, used for monthly reports; or upload the font in **Settings, Reports**. Without it reports use the built-in Helvetica, which draws Latin-1 text only. A path that cannot be loaded fails every report with `Render failed` |
| `ai_daily_calls` | AI calls each client may make per UTC day. Default 200 |
| `[organization]` | Optional single sign-on: an HTTPS `issuer`, `client_id`, a local `secret_file`, a fixed HTTPS `redirect_uri` ending in `/organization/callback/`, and an `[organization.subjects]` map from provider subject to an existing local username |
| `[peer_lists]` | Optional. Maps a site name to a local newline-delimited IP list used to enrich observations |
| `[enrich]` | Source enrichment. `enabled` (default `true`), `data_dir` (default `/enrich`), `geo` (`city` or `country`), `feeds` (a list of feed ids; default: every feed whose terms allow it), `ptr` (`tor`, the default, or `off`). See [Investigation and Insights](Investigation-and-Insights) |
| `[capture]` | `default`: `research` (the default) or `standard`, what every deployment keeps unless its own setting differs. Packet capture: `pcap_dir` (default `/captures`), `pcap_retention_days` (1 to 365, default 14), `payload_kb` (the most a transcript shows, default 256). Packet capture itself is turned on per agent in the console. See [Lateral Movement and Research](Lateral-Movement-and-Research#research-capture) and [Packet Capture](Packet-Capture) |
| `[research]` | `retention_days` (default 30): cleartext passwords, sessions and payload files are removed after this |
| `[fetch]` | Payload fetching. `enabled` (`true` on a new install with `DF_FETCH=1`, else `false`), `egress` (`tor`, the default, `socks5://host:port`, or `direct` with `allow_direct = true`), `tor` (default `tor:9050`), `samples_dir` (default `/samples`), `urlhaus_key_file`, `virustotal_key_file`. `egress = "direct"` without `allow_direct = true` stops the manager at start |
| `[replies]` | Decoy replies by a self-hosted model: `mode` (`auto`, the default, or `off`), `provider` (a profile with `hosted = false`; default the organization's provider), `daily_calls` (default 500). See [AI Summaries](AI-Summaries#decoy-replies) |
| `[agents]` | `auto_update` (default `true`): agents move to the version this manager bundles |
| `[updates]` | `check` (default `true`): the worker asks GitHub once a day whether a newer release is out |
| `[feeds]` | Pull-only exports: `never` (addresses and networks no export ever lists), `misp_min_severity` and `suricata_min_severity` (default `high`), `misp_days` and `suricata_days` (default 30), `misp_tlp` (default `tlp:amber`), `suricata_sid` (the first sid, default 1910000). See [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns) |
| `[intelligence.*]` | TAXII collections per site, for the `intel-worker` |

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
| `webhook` | `url`, `secret_file`, optional `ca_file` |
| `slack` | `url_file` (the incoming-webhook URL) |
| `teams` | `url_file` (the workflow or incoming-webhook URL) |
| `email` | `host`, `port`, `user`, `password_file`, `sender`, optional `ca_file` |
| `pagerduty` | `url` (the Events API v2 enqueue URL), `routing_key_file` |
| `opsgenie` | `url` (the API base, such as `https://api.opsgenie.com`), `key_file` |
| `syslog` | `host`, `port`, `transport` (`tcp`, `tls` or `udp`), optional `framing` (`octet-counting`, the default, or `newline` for a Splunk TCP input or Wazuh), optional `ca_file` |
| `splunk_hec` | `url` (the collector's event URL), `token_file`, optional `ca_file` |
| `connectwise` | `url` (the API base, ending `/apis/3.0`), `company_id`, `public_key`, `client_id`, `private_key_file` |
| `autotask` | `url` (the REST base, ending `/V1.0`), `username`, `integration_code`, `secret_file` |
| `halopsa` | `url` (the instance base), `auth_url` (the token endpoint), `client_id`, `client_secret_file` |
| `sentinel` | `tenant_id`, `client_id`, `client_secret_file`, `dce_url` (the data collection endpoint), `dcr_id` (the data collection rule's immutable id), optional `stream` (default `Custom-DeceptionfieldEvents`), optional `login_url` (a national cloud) |
| `elastic` | `url`, `index`, optional `key_file`, optional `ca_file`. Records only |
| `ndjson` | `path`. Records only |

Every profile may also set:

| Field | Default | Meaning |
|---|---|---|
| `allow_private` | `false` | Lets the destination resolve to a loopback, RFC 1918, CGNAT or IPv6 unique-local address |
| `allow_http` | `false` | Lets its URL be `http://` |

`ca_file` names the certificate (PEM) of a private authority that signed the destination's certificate. With it, the certificate must chain to that file and to no other authority.

Rules:

- An unknown field is refused when a destination is saved.
- MSSP admins can define profiles on **Settings, Destinations** instead. A `[destination_profiles]` table in the file locks that section.
- The manager and the worker read the file at start: restart both after changing a profile in the file.
- A destination keeps the profile's values as they were when it was last saved, so save it again in the console to take up a changed endpoint.
- Removing a profile does not stop a destination that uses it; disable the destination.

The options people set in the console (filter, recipients, board and status fields) are in [Notifications and Integrations](Notifications-and-Integrations).

## `manager.toml`: AI providers

Optional. Each `[ai.<name>]` table is a provider the organization may pick; none is used until someone does. MSSP admins can define them in **Settings, AI** instead.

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
- To change a model, edit `model`: in **Settings, AI** it takes effect within 10 seconds; in the file, restart the manager, the worker and the `ai-worker`.

See [AI Summaries](AI-Summaries).

## `manager.toml`: cloud connectors

Each `[cloud.NAME]` block is a read-only connector to one client's AWS, Azure or GCP account, polled once a minute by the `cloud-worker`. MSSP admins can add connectors in **Settings, Cloud connectors** instead.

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

- The cloud worker reads a credential file at each poll, so a rotated credential is picked up within a minute. A changed block in the file needs a `cloud-worker` restart; a change in the console does not.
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
| `cowrie_log` | `"/cowrie-log/cowrie.json"`: read the sign-ins and sessions Cowrie logged, for research capture |
| `[renderer]` | Optional: a loopback HTTP `url`, `deadline_ms` and `cost_ceiling = 0`. Lets a placement with `render: true` ask a local service for response text. The application holds no model credentials |

## The agent's `agent.json`

On each endpoint, in the agent's state directory. It holds the manager URL and the bind address, written by `enroll`. Everything else an agent does (its plan, capture level, packet capture, updates) comes from the manager.

| Key | Meaning |
|---|---|
| `shared_dir` | Where decoy files with location `shared` are placed. There is no enrolment flag for it; while it is unset, `shared` files go to the `documents` folder |

## Workspace file

A YAML file defines a site's sensor, listeners, assets and placements; see `examples/workspace.yaml` and `examples/multiprotocol.yaml` in the repository. Listeners support `http`, `https`, `tcp` and `ssh`, the protocol decoys (`smb`, `rdp`, `ldap` and the rest), `decoy-host` and `poison-watch`; `tarpit: true` on a `tcp` or `http` listener holds scanners. Edit it in the console (**Operations, Deployments**), or apply it on the host with `validate`, `plan` and `apply`; see [Command-Line Reference](Command-Line-Reference).

## Secrets as files

In `manager.toml` a secret is never written in the file itself. It is a file named by a `*_file` field, holding one secret, at a path relative to the configuration file's directory. A secret typed in the console is stored in the database, encrypted under `secret_file`, and never shown again.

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
| A HaloPSA, Sentinel or Azure connector client secret | `client_secret_file` |
| A private certificate authority | `ca_file` |
| A URLhaus or VirusTotal key | `[fetch] urlhaus_key_file`, `virustotal_key_file` |
| An AWS connector secret | `secret_access_key_file` |
| A GCP connector key | `service_account_file` |
| The single sign-on client secret | `[organization] secret_file` |

- The worker reads a destination's secret file each time it sends; the cloud worker reads a credential file at each poll; an AI key is read for each call. So replacing a file's content takes effect without a restart.
- Secrets are never stored in the database in clear, returned by the API, shown again in the console, written to the audit log or logged.
- Give the files the same owner and mode as `manager.toml`: uid 10001, mode 0600.

## See also

- [Operations Runbook](Operations-Runbook)
- [System Architecture](System-Architecture)
- [Security Model](Security-Model)
- [Notifications and Integrations](Notifications-and-Integrations)
- [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance)
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [canaries.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/canaries.md)
