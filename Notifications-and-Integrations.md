# Notifications and Integrations

This page covers how incidents leave the manager: destination types, the split between profiles and options, per-client routing, PSA tickets, SIEM output and OCSF, delivery states and replay, testing a destination, health notices and emailed reports. The pull-only feeds (blocklists, MISP, Suricata, metrics) are on [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns).

## Notices and records

Two kinds of thing are delivered:

- A **notice** is one incident event sent to one destination: a signed webhook, a chat message, an email, a page, a SIEM event or a PSA ticket update.
- A **record** is one observation sent to one destination, for SIEM and archive use.

Every notice and record carries an OCSF Detection Finding.

Nothing is sent by the request that raised or moved the incident. The notice is stored in the same transaction as the incident change, and the `worker` service sends it.

## Destinations and scopes

| Scope | Carries | Edited in | Types |
|---|---|---|---|
| Install-wide `[destinations]` in `manager.toml` | Records, every client | The configuration file | `elastic`, `ndjson`, `splunk_hec`, `syslog` |
| Site | Records of that site | The console: **Operations, Site destinations** | `elastic`, `ndjson`, `splunk_hec`, `syslog`, `sentinel` |
| Organization (`org`) | Notices of every client | The console at `/app/destinations`, or the API | Every notice type below |
| Client | Notices of that client | The console at `/app/clients/SLUG/destinations`, or the API | Every notice type below |

**Warning:** destinations under `[destinations]` in the configuration file are install-wide. They receive every client's observation records, whatever the mode. Use them only for a destination that is meant to see all clients, such as your own SIEM. They are shown read-only on **Settings, Destinations**. In MSSP mode a site destination can use only profiles that carry a `sites` restriction.

Who edits what:

| Scope | Edit | Read |
|---|---|---|
| Organization destinations | Organization administrators | Organization analysts |
| Client destinations | The client's admins and organization administrators | Organization analysts. Client viewers have no access |

Notice destination names are one namespace across the organization scope and every client scope.

## Profiles and options

A destination is built from two parts, usually owned by two different people.

| Part | Where | Who | Holds |
|---|---|---|---|
| **Profile** | **Settings, Destinations** in the console, or `[destination_profiles.NAME]` in `manager.toml` | MSSP admins, or whoever administers the host | The endpoint and its secrets (typed in, stored encrypted; or the paths of secret files in `manager.toml`) |
| **Options** | The console or the API | Organization or client administrators | The filter and the type's own fields |

People choose a profile by name and never see or change what it holds. Options can never set an endpoint, a secret or a file path; a save that tries is refused. If no profile is listed when you add a destination, an MSSP admin has to add one first: see [Operations Runbook](Operations-Runbook#add-a-destination-profile) and [Configuration Reference](Configuration-Reference). A `[destination_profiles]` table in `manager.toml` locks the profiles in the console.

**Secrets in a console profile.** A profile's `*_file` field in the console takes the secret itself, never a path on the host; a secret kept in a file is named in `manager.toml`. A path typed into the console in 0.2.4rc1 is refused, not read: that destination's deliveries say `A file path entered in the console is not used: enter the secret itself there, or name the file in manager.toml`. Retyping a profile's secret leaves destinations saved earlier working; migration 0054 repaired those 0.2.4rc1 had left without their secret. A destination whose secret is gone says `The secret this destination was saved with is no longer stored: save the destination again`. A changed profile needs **Settings, Destinations** and so a recent second factor; see [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#settings-in-the-console).

A destination keeps the profile's values as they were when it was last saved, so save it again to take up a changed endpoint. Removing a profile does not stop a destination that uses it; disable the destination.

## Destination types

| `type` | What is sent |
|---|---|
| `webhook` | The notice as JSON, signed (see below) |
| `slack` | One message per notice: a headline, the incident's facts and a link |
| `teams` | One Adaptive Card 1.4 per notice |
| `email` | One plain-text message per notice, subject `[DF-INC-<uid>] <severity> <event>`, with the notice as JSON at the end. STARTTLS is required: without it nothing is sent and the notice is rejected |
| `pagerduty` | One alert per incident, keyed `df-<uid>`: `opened`, `raised` and `reopened` trigger it, `acknowledged` acknowledges it, `resolved` resolves it |
| `opsgenie` | One alert per incident with alias `df-<uid>`: created, acknowledged and closed the same way |
| `syslog` | One CEF line per notice or record in an RFC 5424 message, over TCP, TLS or UDP. Over TCP and TLS, `framing` is `octet-counting` (the default) or `newline`, for a Splunk TCP input or a Wazuh manager |
| `splunk_hec` | One HEC request per batch; each event's `fields.df_id` is its id, the same on every retry |
| `connectwise`, `autotask`, `halopsa` | One ticket per incident (see PSA tickets) |
| `sentinel` | Notices and records as rows of a Log Analytics custom table, through the Azure Monitor Logs Ingestion API |
| `elastic` | Records only, through the bulk API |
| `ndjson` | Records only, appended to a local file |

For SMS, point a `webhook` destination at an SMS gateway or an automation that sends the text. A native SMS destination is on the [Roadmap](Roadmap). Setting up Microsoft Sentinel, with the repository's `scripts/azure-sentinel-setup.sh` that creates what it needs in Azure: [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns#microsoft-sentinel).

**Private certificate authorities.** A self-hosted Splunk, Elasticsearch, webhook receiver, syslog receiver or mail server often has a certificate from your own authority: give the profile that authority's certificate as `ca_file`. The destination's certificate must then chain to it, and its name must still match. A certificate that fails the check holds the delivery as `delayed` with `Destination certificate not trusted`, and nothing is sent.

## Add a destination

**Add a destination** asks for:

1. A name. It is fixed afterwards, as is the type.
2. A profile.
3. The options for the profile's type.

Every notice type takes a filter:

| Option | Meaning |
|---|---|
| `min_severity` | `low` (the default), `medium`, `high` or `critical`. The incident's severity when the event happened must be at least this |
| `events` | Which of `opened`, `raised`, `reopened`, `acknowledged`, `resolved` to send. Left out, PagerDuty, Opsgenie and the three PSA types take all five, so the alert or ticket follows the incident; the others take `opened`, `raised` and `reopened` |
| `clients` | Organization scope only: client slugs. Empty means every client |

Type fields:

| `type` | Options |
|---|---|
| `email` | `to`: 1 to 10 addresses |
| `splunk_hec` | `sourcetype` (default `deceptionfield:ocsf`), optional `index` |
| `connectwise` | `board_id`, `company` (the company identifier), `close_status` and `reopen_status` (status names), `close_on_resolve` (default `true`) |
| `autotask` | `queue_id`, `company_id`, `priority`, `close_status`, `reopen_status` (status ids), `close_on_resolve` |
| `halopsa` | `tickettype_id`, `client_id` (the Halo customer), `close_status`, `reopen_status` (status ids), `close_on_resolve` |

Edit changes the options or switches to another profile of the same type. Clearing Enabled stops new notices.

## Per-client routing

For an incident event, the candidates are the enabled destinations at organization scope and at the incident's client's scope. Then, in order:

1. **The client's routing mode for the destination's type.**
2. **The destination's filter**: severity, events, and at organization scope the client list.

One notice is queued per remaining destination. A destination disabled or added later changes only future events.

| Mode | Console wording | Effect |
|---|---|---|
| `inherit` | Organization and client destinations (the default) | Keeps both |
| `override` | Client destinations only | Keeps only the client's own |
| `off` | None | Keeps none |

Routing is set per destination type, on the client's destinations page below its destinations. Only organization administrators change it.

## PSA tickets

An incident has one ticket at each PSA destination (ConnectWise, Autotask or HaloPSA).

- **Marker.** The ticket's summary (ConnectWise, HaloPSA) or title (Autotask) starts with `[DF-INC-<uid>]`, where `<uid>` is the incident's UUID. Do not remove the marker from a ticket. The uid is unique across installs, so two installs sharing a PSA never touch each other's tickets.
- **What each notice does.** The first notice to arrive creates the ticket, with the notice as its description. After that `raised` and `acknowledged` add a note; `reopened` adds a note and, if the ticket was closed by a resolve, sets `reopen_status`; `resolved` adds a note and sets `close_status` unless `close_on_resolve` is `false`.
- **One ticket, also after a crash.** The manager records that it is about to create the ticket before it calls the PSA. Until the ticket's id is stored, every attempt first searches the PSA for the marker and adopts the ticket it finds instead of creating another. Two workers never work on one ticket at once: the second is delayed with `Ticket busy`.
- **Notes are delivered at least once.** If the worker stops after a note was added but before the delivery was marked done, the retry adds the note again. Creating, closing and reopening happen once.
- **Failures.** A 4xx answer to the search or the create rejects the notice and marks the ticket failed; fix the profile or options and replay the delivery.
- **One way.** Closing or commenting on the ticket in the PSA changes nothing in Deceptionfield.

## SIEM and OCSF

Every notice has an `ocsf` key: an OCSF 1.3.0 Detection Finding (class 2004).

| Field | Value |
|---|---|
| `class_uid`, `category_uid` | 2004, 2 |
| `activity_id` | 1 create (`opened`), 2 update (`raised`, `reopened`, `acknowledged`), 3 close (`resolved`) |
| `severity_id` | low 2, medium 3, high 4, critical 5 |
| `status_id` | open 1, acknowledged 2, resolved 4 |
| `finding_info.uid` | The incident's uid |
| `finding_info.title` | Its rules' titles, most severe first |
| `attacks` | One entry per MITRE ATT&CK technique of the incident's rules |
| `evidences[0].src_endpoint.ip` | The source of a network incident |
| `device.uid`, `actor.user.name` | The host and local user of a file incident |

Every notice and record of one incident has the same `finding_info.uid`, so a SIEM can fold them into one finding.

Every observation record (NDJSON, Elasticsearch, syslog, Splunk) also has an `ocsf` key: the Detection Finding of the observation's finding and its incident, or `null` when the observation raised no finding. A strict Elasticsearch mapping must allow this key.

Each record also says who, where and what:

| Field | Value |
|---|---|
| `actor` | Who touched a decoy file: the user, the program and its process id. `repeats` instead, for a count of further openings |
| `planted` | For a stolen password: the host it was read on, and the file |
| `decoy` | For a decoy file: its title, its name, and where it was put |
| `token` | The label and kind of the canary token or honey account |
| `finding` | The rule, severity, title and incident, and `alert`: `opened` or `raised` for something new, `repeat` for more of the same |

**Health records.** When a sensor, a decoy or a destination fails, and when it recovers, every record destination gets a line with `"schema": "deceptionfield.health/1"`, queued and retried as findings are. An optional heartbeat lets a SIEM notice that the manager itself is gone. Both are in **Settings, Health and backups**.

**Wazuh.** Rules and an agent configuration are in the repository's `integrations/wazuh`: one alert per incident, and one when a decoy dies. See [Wazuh](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/wazuh.md).

## The webhook

Each request is a `POST` of the notice as JSON with three headers:

| Header | Value |
|---|---|
| `X-DF-Timestamp` | Unix seconds when it was signed |
| `X-DF-Signature` | `v1=` and the hex HMAC-SHA256, keyed with the shared secret, of the timestamp, a dot and the raw body |
| `X-DF-Delivery` | The notice's `id`, the same on every retry |

Verify the signature over the bytes as received, before parsing them, and refuse a timestamp more than 5 minutes from your clock. Answer 2xx once the notice is stored. Keep the `X-DF-Delivery` values you have handled and ignore a repeat. The repository's notifications document has a reference verifier.

The notice body has `schema` (`deceptionfield.notice/1`), `id`, `event`, `sequence`, `incident`, `snapshot` (the incident as it was when the event happened) and `ocsf`. `incident.url` is absolute only when a public address is set (**Settings, Reachability**, or `public_url`); without it chat, email and paging messages leave the link out.

## Delivery states, order and retries

| State | Meaning |
|---|---|
| `queued` | Waiting for the worker |
| `leased` | The worker has claimed it (a lease lasts 45 seconds) |
| `acknowledged` | The destination answered 2xx |
| `written` | Sent to a destination that gives no answer (syslog and NDJSON) |
| `delayed` | A 408, 429, 5xx or connection failure; retried with a growing, randomised wait of up to 5 minutes, without a limit on attempts. A `Retry-After` from the destination is honoured, up to 5 minutes |
| `rejected` | Any other answer, or the outbound guard refused the address. Not retried on its own |

- **Events.** `opened`, `raised` (a new finding raised the severity), `reopened`, `acknowledged` and `resolved`. Each is queued once per destination.
- **Order.** An incident's notices to one destination are sent in the order they were queued. A later notice waits while an earlier one is still queued or delayed, so a resolve never overtakes a delayed trigger. A rejected notice does not hold the others back.
- **Pace.** The worker takes up to 100 deliveries per destination per pass and spends at most 30 seconds sending them.
- **At least once.** Receivers should deduplicate: a webhook receiver on `X-DF-Delivery`, Splunk on `fields.df_id`; PagerDuty and Opsgenie deduplicate on the alert key.

A delivery's reason comes from a fixed list of sentences, never from what the remote end said: for example `HTTP 503`, `Destination unavailable`, `Destination address refused`, `Ticket busy`.

### The delivery log and replay

Open a destination's name to see its delivery log (`/app/destinations/ID`): each notice with its incident, event, state, attempts, reason, due time and replays, newest first, with a state filter and Load more. Test sends are listed there too.

**Replay** queues a rejected delivery again. Fix the cause first (the profile, the options, the remote side). Over the API: `POST /api/v1/deliveries/{id}/replay`.

## Testing a destination

**Send test** asks the worker to try the destination and shows a fixed sentence as the result, such as `Test delivered` or `Access confirmed`. The page waits about 30 seconds; after that it says the test is queued, and the result appears in the Last test column on reload. A test result is kept when the destination is edited, and says when it predates the last change.

| Type | What a test does |
|---|---|
| Webhook, Slack, Teams, email, syslog, Splunk, Sentinel | One test notice (`"test": true`, incident `INC-0`, source `192.0.2.1`) |
| PagerDuty, Opsgenie | **A real alert**, resolved or closed straight after. It can page whoever is on call |
| A PSA | One authenticated read; no ticket is created |

## Health notices

When a sensor goes silent, a decoy stops serving or a destination fails for longer than the hold (5 minutes by default), the worker sends one notice, and another when it recovers. They go to chat, email and webhook destinations: the organization's by default, the client's too, or none (**Settings, Health and backups, Health notices go to**). A health notice has the shape of an incident notice, with the reference `HEALTH`. It is sent once, outside the delivery queue. PagerDuty, Opsgenie and the PSAs get none; syslog, Splunk, Elasticsearch, Sentinel and archive files get [health records](#siem-and-ocsf) instead. See [Monitoring and Client Portal](Monitoring-and-Client-Portal#health-history-and-health-notices).

## Emailed reports

Scheduled monthly reports go as a PDF through the organization email destination named in **Settings, Reports**, to the recipients each client lists. See [Reports and Usage](Reports-and-Usage#email).

## Outbound rules

Before every send the worker resolves the destination's host and checks each address.

- Always refused: link-local addresses (including the cloud metadata address `169.254.169.254`), unspecified, multicast and reserved addresses, and anything else that is not globally routable.
- Loopback, RFC 1918, CGNAT and IPv6 unique-local addresses are refused unless the profile sets `allow_private = true`.
- `http://` URLs are refused unless the profile sets `allow_http = true`.

A profile is checked when it is saved, too: a private or plain-HTTP address without its flag is refused then, with the reason. A refused send is `rejected` with `Destination address refused`. HTTP requests ignore proxy environment variables, follow no redirects (a 3xx answer is a rejection) and time out after 10 seconds. See [Security Model](Security-Model).

## See also

- [Incidents and Response](Incidents-and-Response)
- [Configuration Reference](Configuration-Reference)
- [Operations Runbook](Operations-Runbook)
- [Troubleshooting](Troubleshooting)
- Repository docs: [notifications.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md)
