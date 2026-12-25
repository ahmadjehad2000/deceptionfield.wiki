# Organization, Clients and Sites

This page covers how access is organised: the organization, its clients and their sites, every role and what it can do, invitations, API tokens, the audit log, quotas and branding.

## The tenancy model

Access is organised as **Organization > Client > Site**.

- An **organization** is the install. It has one mode: `single` (one client, named `default`) or `mssp` (many clients).
- A **client** is one customer or environment. It owns sites, members, destinations, canary tokens, reports and a retention quota.
- A **site** has sensors (Docker sensors and agents), which serve decoys. Findings and incidents belong to one client and one site.

Switch mode in the setup wizard, with `PATCH /api/v1/org`, or on the host with `deceptionfield org mode mssp`. Adding a second client in single mode is refused. The mode cannot change back to `single` while more than one client besides `default` is live.

Client and site slugs are 1 to 50 characters: lowercase letters, digits and hyphens, starting with a letter. A client's slug is fixed once created. A client's name cannot be blank.

Site names and sensor names are unique across the whole install, not per client. Prefix them with the client slug, such as `acme-hq` and `acme-hq-web1`.

A user who cannot see an object gets "not found", never "forbidden". A missing grant never reveals that something exists.

## Roles

A role is granted at one level: organization, client or site. Each grant expands into an effective role on each site it covers, and the strongest role wins.

| Grant | Level | Effective role on its sites |
|---|---|---|
| `mssp_admin` | organization | operator, on every site of every client |
| `mssp_analyst` | organization | analyst, on every site of every client |
| `client_admin` | client | operator, on the client's sites |
| `client_viewer` | client | viewer, on the client's sites |
| `viewer`, `analyst`, `engineer`, `operator` | site | that role, on that site |

The site roles: viewers read; analysts and operators dispose findings (acknowledge and resolve incidents); engineers change placements and exceptions; operators also apply, reset, enroll and replay.

At least one `mssp_admin` must always remain.

### What each role can do

| Task | `mssp_admin` | `mssp_analyst` | `client_admin` | `client_viewer` | Site roles |
|---|---|---|---|---|---|
| See clients, sites, findings, incidents | all clients | all clients | own clients | own clients (read-only portal) | own sites |
| Acknowledge, resolve and reopen incidents; assign, add notes, mark a source as expected | yes | yes | yes | no | analyst and operator only |
| Ask for an AI summary of an incident | yes | yes | yes | no | analyst and operator only |
| Read the organization settings; change mode, branding, AI provider | yes | no | no | no | no |
| Edit **Settings** (reachability, sign-in, capture, providers, connectors, profiles, feeds, agents, backups), from a session with a recent second factor; reset someone's second factor; deactivate and activate accounts | yes | no | no | no | no |
| Reveal a captured password; download a payload or a packet capture | yes | no | no | no | no |
| Write and turn on custom detections; turn playbook packs on | yes | read | no | no | no |
| See Sources and Insights | all clients | all clients | own clients | own client | own sites |
| See Campaigns | yes | yes | no | no | no |
| Create, archive and restore clients | yes | no | no | no | no |
| Create sites, save the profile and decoy plan | yes | no | own clients | no | no |
| Issue enrolment tokens and deployment kits; revoke agents and tokens | yes | no | own clients | no | no |
| Create, disable and enable canary tokens and tripwires | yes | no | own clients | no | no |
| Read a client's cloud connector states | yes | yes | own clients | no (403) | no |
| Invite and remove members | yes | no | own clients | no | no |
| Edit organization destinations | yes | read only | no | no | no |
| Edit a client's destinations | yes | read only | own clients | no (403) | no |
| Change a client's routing | yes | no | no | no | no |
| Turn AI summaries on or off for a client | yes | no | own clients | no | no |
| Request, retry and regenerate monthly reports | yes | no | own clients | no (403) | no |
| Download ready reports | yes | yes | yes | yes | no |
| Read the usage export | all clients | all clients | own clients | no (403) | no |
| Read the audit log | every event | no (404) | own clients' events | no (404) | no (404) |
| Replay a rejected notice | yes | no | own clients' destinations | no | no |
| Replay a rejected observation record | yes | no | yes | no | operator of the site |
| Create and revoke their own API tokens | yes | yes | yes | yes | yes |
| Manage their own settings, second factors, API tokens and devices (**Your settings**) | yes | yes | yes | yes | yes |

The console only hides controls. What enforces a role is the API, which refuses the call.

Any one of a user's roles on a site counts. A viewer or engineer cannot acknowledge an incident unless another of their roles on that site is analyst or operator (for example an MSSP analyst who is also a site engineer may act).

## The client portal role

The portal is the `client_viewer` role. It is not a separate product or sign-in: invite a person to a client as a client viewer and they are a portal user.

A user is a portal user when every grant they hold is `client_viewer`. An organization role, a site role or a stronger role on any client ends it, including a grant on an archived client. What a portal user sees is in [Monitoring and Client Portal](Monitoring-and-Client-Portal).

## Invitations

People join a client by invitation. There is no route that adds an existing username directly.

1. On the client page, a client admin (or an organization administrator) chooses Invite and a role: `client_admin` or `client_viewer`. Over the API an invitation lasts 1 to 30 days (default 7).
2. The console shows the invitation page address (`<this console>/app/invite`) and the token in two separate boxes. The token cannot be shown again; only its digest is stored. Send both through a channel you trust: whoever holds the token gets the role.
3. The invited person opens `/app/invite` (public, no sign-in), enters the token, a username and a password of 12 to 128 characters, and then signs in at `/login/`. At that first sign-in they add a second factor: an authenticator app or a passkey.
4. If the person is already signed in, only the token is sent and the role is added to that account.

Rules worth knowing:

- A token works once.
- An unknown, used or expired token, an archived client, or an inviter who is no longer an admin of the client all give "Invitation is not valid".
- A taken username, or a signed-in user who already has a role on the client, gives its own message and leaves the invitation usable.
- Pending invitations are deleted when their issuer stops being an admin of the client and when the client is archived. Restoring the role or the client does not bring them back.
- Revoke a pending invitation from the client page. To undo an accepted one, remove the member instead.

Organization and site roles are not given by invitation. Grant them on the host:

```sh
deceptionfield grant USER --org-role mssp_analyst
deceptionfield grant USER --site acme-hq --site-role analyst
deceptionfield revoke-access USER --org
```

See [Command-Line Reference](Command-Line-Reference) for how to run these through Compose.

## Single sign-on

Optional, set by an MSSP admin on **Settings, Sign-in**, or on the host in the `[organization]` table of `manager.toml`: an HTTPS issuer, a client id, a client secret, a fixed redirect URI ending in `/organization/callback/`, and a map from provider subject to an existing local username. Single sign-on users skip the local second factor: their identity provider asks for its own. See [Configuration Reference](Configuration-Reference) and [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance).

## API tokens

Each user can create personal API tokens for the REST API and the MCP server.

- A token is shown once, when created. Only a SHA-256 digest is stored, so a lost token cannot be recovered: revoke it and make another.
- Expiry is 1 to 365 days, or never.
- Creating and revoking a token need a browser session. A token cannot create or delete tokens.
- A token can do no more than its user. It stops working when its user is deactivated or loses every grant.
- A token can read install settings but never change them (403 `step_up_required`): a change needs a console session with a recent second factor. See [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#settings-in-the-console).
- Token issue and revoke are written to the audit log.

See [API and MCP](API-and-MCP).

## Archiving a client

Archiving a client stops it completely. Its sites grant nothing, and its sensors are refused on the wire with the same 403 that a revoked credential gets, so collection stops.

- Only an organization administrator archives or restores a client (the Archive control on the client page, or `deceptionfield client archive SLUG`).
- Archiving is refused if the client is already archived or if no live client would remain.
- Restoring works from the Show archived clients list on the dashboard. In single mode it works only while no other client is live.
- Archived clients have no detail page. Users cannot change anything on an archived client, but the CLI can still remove its grants with `revoke-access`.
- An archived client's cloud connectors show `disabled`, and its pending invitations are deleted.

## Audit log

The audit log records who did what: time, actor, action, client, target and detail. It is append-only; a PostgreSQL trigger rejects UPDATE and DELETE.

Events written include:

| Area | Actions |
|---|---|
| Access | grants, revokes, token issue and revoke, `enrollment.issue`, `enrollment.redeem` |
| Tenancy | client and site creation, archiving and unarchiving, `client.quota`, `site.quota`, `retention.purge`, mode changes |
| Sign-in | `mfa.add`, `mfa.remove`, `mfa.recovery-codes`, `mfa.recovery-used`, `mfa.reset`, `mfa.lockout`, `mfa.step-up`, `signin.lockout`, `user.deactivate`, `user.activate` |
| Settings and maintenance | `setting.change`, `setting.reset`, `reachability.test`, `backup.request`, `diagnostics.download` |
| Incidents | `incident.acknowledge`, `incident.resolve`, `incident.reopen`, `incident.assign`, `incident.note`, `incident.summary.request` |
| Research and capture | `finding.reveal-password`, `payload.download`, `capture.download`, `capture.transcript`, `sensor.packet-capture` |
| Feeds | `blocklist.create`, `blocklist.update`, `blocklist.delete` |
| Destinations | `destination.save`, `destination.disable`, `destination.probe`, `routing.set`, `delivery.replay` |
| Tokens | `canary.create`, `canary.disable`, `canary.enable`, `client.plan` |
| AI opt-in | `client.ai.enable`, `client.ai.disable` |
| Organization | `org.alert_channel.clear` |
| Reports | `report.request`, `report.regenerate`, `client.report_recipients.set` |
| MCP | `mcp.call` |

What is never in the audit log: a destination profile's contents, a secret or a setting's secret value, an enrolment or invitation token, a canary token's label, `match` or lure, or the argument text of an MCP call.

Read it with `GET /api/v1/audit` (paginated, newest first, filters `client` and `action`). An organization administrator sees every event; a client admin sees only their clients' events; anyone else gets 404.

Commands run on the host act as a system actor (`cli:<host user>`) and are audited the same way.

## Quotas

Two retention quotas limit how many observations are kept:

| Quota | Default | Set with |
|---|---|---|
| Per client, across all its sites | 1,000,000 observations | `deceptionfield client quota SLUG N` (N is at least 1; audited as `client.quota` with the old and new values) |
| Per site | 250,000 observations | `deceptionfield quota SITE MAX_OBSERVATIONS` (at least 1; audited as `site.quota`) |

**A full site never refuses a new hit.** It forgets old ones, the least important first: hits that raised nothing, then low, medium, high and, last of all, critical ones; an incident's repeats go before the hit that opened it. A health notice goes out at 80 percent and when it starts to forget, and the audit log says once a day what was forgotten (`retention.forget`). What was sent to a SIEM or an archive stays there. Before 0.2.5 a full site turned new hits away.

**Keep hits for a number of days**: **How long hits are kept** on the client's Settings tab, or `deceptionfield site keep SITE DAYS` (`all` turns it off). MSSP admins only, off by default. Age alone decides, also for incidents that are still open.

See [How much is kept](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md#how-much-is-kept).

Preview or run retention for a site with `deceptionfield retention SITE DAYS [--execute]`, where `DAYS` is 1 to 36500. Each `--execute` run is audited as `retention.purge`.

## Branding

Branding belongs to the organization and applies to the staff console, the portal and the monthly reports.

| Setting | Rule |
|---|---|
| Display name | At most 80 characters. Sets the page title and the header text (replaced by the logo when one is set) |
| Primary and accent colours | Strict `#rrggbb` only; anything else is ignored |
| Logo | A PNG of at most 100 KiB; anything else is ignored |

Set it in the setup wizard's Brand step or with `PATCH /api/v1/org`. The `branding` object is replaced whole, so send every key you want to keep. With a display name set, the product's own name does not appear anywhere in a monthly report.

## See also

- [Monitoring and Client Portal](Monitoring-and-Client-Portal)
- [API and MCP](API-and-MCP)
- [Security Model](Security-Model)
- [Command-Line Reference](Command-Line-Reference)
- Repository docs: [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [api.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/api.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md)
