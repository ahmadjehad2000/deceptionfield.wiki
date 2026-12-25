# Monitoring and Client Portal

This page covers how to see which client needs attention and what is wrong there: the dashboard ranking, the health states of sensors, decoys, surfaces and deliveries, the coverage score, health history and health notices, and what a client's own people see in the read-only portal.

## How monitoring works

Every value is worked out when you ask, from the sensors' last reports, the canary tokens, the incidents and the delivery queue, and each is one of a fixed set of states. So the pages always show the current state.

Since 0.2.4 the worker also records each change of state once a minute, for the [health history](#health-history-and-health-notices), and sends a health notice when a bad state lasts.

## The dashboard

`/app/` opens with [Insights](Investigation-and-Insights#insights): headline figures, findings over time, ATT&CK techniques, the busiest sources, a world map and cross-client campaigns. Under them is the ranked client overview: a table of the clients you can see, the one that most needs attention first.

The order is decided by the server; the console does not re-sort:

1. Worst severity among the client's unresolved incidents (critical first; a client with none comes last).
2. Number of unresolved incidents, most first.
3. Attention count, highest first: sensors that are `stale` or `silent`, plus decoys that are `drifted`, `absent` or `failed`, plus deliveries that are `failing` or `backlog`.
4. Slug, alphabetically.

| Column | Shows |
|---|---|
| Client | A link to its page |
| Worst open severity | The highest severity among unresolved incidents |
| Open incidents | Incidents that are open or acknowledged |
| Coverage | A percent, or No plan yet |
| Sensor, decoy and delivery issues | In words, for example `2 silent, 1 stale`, or None |

Above the table, search by name, keep the clients whose worst open severity is at least medium, high or critical, or only those with something to look at. The order stays the server's.

In single mode the page is headed Protected environment and shows the one environment's name, its open incidents and its monitoring view directly.

Organization administrators also get an Add client button and a Show archived clients toggle.

## The client page

A client is one place with tabs: **Overview** (its five most severe unresolved incidents, expected sources, **Finish setting up**, the coverage figure and how many of its agents and sensors are healthy), **Incidents**, **Monitoring**, **Agents** (agents with **Update agents automatically** and a page each, enrolment tokens, Docker sensors, what decoys capture), **Decoys** (the decoy plan, breadcrumbs, canary tokens, cloud connectors), **Destinations**, and **Settings** (reports with their email recipients, members and invitations, decoy identity, AI, archive). A tab shows what your role can see. Links to a section from before (`#reports`) open its tab.

## The client monitoring page

`/app/clients/SLUG/monitoring` shows one client's health in tables. Every state is shown in words and rows that need attention are marked. **Check reach** is its only control.

| Table | Columns |
|---|---|
| **Coverage** | The score as a bar and words, and the coverage map with each surface's state, detail and when it was last touched |
| **Can anyone reach them?** | The last [reach check](#check-reach), one row for each agent that tried |
| **Sensors** | Name, site, state, last seen, mode (network or endpoint) and agent version |
| **Decoys** | Name, kind (listener or file), sensor, state, when it was last touched and the reason for a failed one |
| **Delivery** | Destination, type, scope (organization, client or site), state, pending, delayed, rejected in 24 hours, oldest pending and last test |

## Sensor states

A sensor is a Docker sensor or an enrolled agent.

| State | Decided by | Needs attention |
|---|---|---|
| `retired` | The sensor was retired or revoked. Checked first, so a retired sensor is never healthy | no |
| `never` | It has not reported yet | no |
| `healthy` | Its last report is less than 90 seconds old | no |
| `stale` | Its last report is less than 15 minutes old | yes |
| `silent` | Its last report is older than that | yes |

## Decoy states

A decoy is a listener (a network decoy) or a decoy file an agent placed. The list comes from the sensor's last report.

| State | Decided by | Needs attention |
|---|---|---|
| `ok` | A listener that reports ready, or a file that is present | no |
| `starting` | A listener that is not ready and gives no reason | no |
| `failed` | A listener that is not ready and gives a reason, or a file the agent could not place. The reason is shown (up to 120 characters) | yes |
| `drifted` | A file that was changed on the host | yes |
| `restoring` | A file the agent is putting back | no |
| `absent` | A file that is missing | yes |
| `unknown` | The sensor is not `healthy`, or the report has an entry the manager does not understand | no: the sensor's own state already does |

Every decoy of a sensor that is not `healthy` is `unknown`. An old report is not evidence of what is on the host now. A retired sensor has no decoys.

## Surface states and the coverage map

The coverage map has one row per surface: `network`, `endpoint` and `tokens`, then `identity`, `cloud` and `ai` when the client's profile names them or the client has such a tripwire.

The console words the states **Decoys up**, **Decoys down** and **No decoys**; the API says `protected`, `degraded` and `unprotected`. They say that a decoy works, not that anybody can reach it.

| Surface | `protected` | `degraded` | `unprotected` |
|---|---|---|---|
| `network` | At least one healthy network sensor has a listener that is `ok` | The client has sensors for the surface, but none is healthy with a working decoy | No sensor for the surface |
| `endpoint` | At least one healthy sensor has a decoy file that is `ok` | As above | No sensor for the surface |
| `tokens` | The client has at least one active URL or DNS canary token | | No active canary token |
| `cloud` | An active honey credential whose connector is `ok` | Tokens, but no working connector | None |
| `identity` | An active AD account token, or an active Entra user token whose Azure connector is `ok` | Only Entra tokens and no working connector | None |
| `ai` | At least one active AI-agent tripwire | | None |

A fourth state, `planned`, marks a surface of the profile that nothing can cover yet.

- A network sensor is a Docker sensor or an agent in network mode. The listeners of an agent in endpoint mode do not count toward `network`.
- A sensor counts for `endpoint` when it is an agent in endpoint mode or its report lists decoy files.
- Retired sensors are left out.
- The detail column says how many sensors have a working decoy, for example `1 of 3 sensors healthy with a working decoy`.

### Last touched

The manager keeps when each decoy and bait file was last touched, apart from the hits, so neither an agent's restart nor a clean-up turns it into *Never*. Expected sources, exceptions and reach checks don't count.

### Check reach

A decoy behind a firewall rule that nobody opened is as silent as a quiet network. **Check reach** (client or MSSP admin, at most once in ten minutes) has the client's agents open a connection to each other's decoys, send nothing and close it. The page then says, for example, *media-1 reaches 3 of 31 decoys*, which it does not reach, and why.

- It raises no alert and is not counted. Whoever sends even one byte meanwhile, from the same machine, raises what they always would. Your own firewall or IDS will see the connections.
- **Settings, Check reach every (days)** does it by schedule (off by default); an agent that lost its way to a decoy is then a health notice.
- An agent never tries a public, loopback, link-local or cloud metadata address, or itself, whoever asks. `"reach": false` in its `agent.json` refuses all of it.
- Not checked: machines without an agent, agents older than 0.2.5, UDP decoys and decoy hosts.

See [Monitoring](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/monitoring.md#check-reach).

### Coverage score

The coverage score is the percent of the `network`, `endpoint` and `tokens` surfaces that are `protected`, rounded down: 0, 33, 66 or 100.

- A client with no saved profile has no score (shown as No plan yet).
- A new client with a profile and nothing deployed reads 0.
- The dashboard, the client page and the client list in the API give the same number. The client page words it as surfaces supported.

## Delivery states

There is one row per enabled destination that carries the client's data: site and installation destinations (observation records) and the organization and client destinations that the client's routing lets its incident notices reach.

| State | Decided by | Needs attention |
|---|---|---|
| `failing` | A delivery was rejected in the last 24 hours, or the destination's last completed test failed | yes |
| `backlog` | The oldest waiting delivery is more than 5 minutes old | yes |
| `idle` | Nothing was ever sent to it for this client | no |
| `ok` | None of the above | no |

The states are checked in that order, so a destination that is both failing and behind shows `failing`. Each row also gives the number waiting (which includes the delayed ones), the number delayed, the number rejected in 24 hours, the time of the oldest waiting delivery and the result sentence of the last test. A row never contains the destination's address, configuration or secret.

To act on a failing destination, open its delivery log; see [Notifications and Integrations](Notifications-and-Integrations).

## Health history and health notices

Once a minute the worker compares every subject's state with the last one it recorded and writes a row for each change: a sensor (`healthy`, `stale`, `silent`), each decoy listener of a reporting sensor (`ok`, `failed`), its packet capture while on (`ok`, `failed`), each destination that carries the client's records or notices (`ok`, `backlog`, `failing`, `idle`), how full each site is (`ok`, `filling`, `full`) and whether an agent still reaches the decoys it did (`ok`, `lost`). Rows are kept 90 days (**Settings, Health and backups, Health history kept**).

An agent's **Status** tab shows a strip per subject over the last 7 days and the list of changes. Over the API: `GET /api/v1/clients/{slug}/health-history`.

**Health notices.** A change to a bad state (`stale`, `silent`, `failed`, `failing`, `backlog`, `filling`, `full`, `lost`) that is still the latest after **Hold before a health notice** (5 minutes by default) sends one notice; the return to a good state sends a second. A restart or a short blip sends nothing. Notices go to chat, email and webhook destinations: by default the organization's only (**Health notices go to**: `org`), or the client's own as well (`all`), or nowhere (`off`). A health notice has the shape of an incident notice with the reference `HEALTH`. It is sent once, outside the delivery queue. PagerDuty, Opsgenie, syslog, Splunk and the PSAs get no health notices.

## The client portal

The portal is the `client_viewer` role. It is not a separate product or sign-in: invite a person to a client as a client viewer and they are a portal user. See [Organization, Clients and Sites](Organization-Clients-and-Sites) for invitations.

A user is a portal user when every grant they hold is `client_viewer`. An organization role, a site role or a stronger role on any client ends it.

### What a portal user sees

| Area | What they get |
|---|---|
| Landing | With one client, `/app/` goes straight to that client's monitoring page. With several, the ranked overview of their own clients, each linking to its monitoring page |
| Header | Monitoring, Incidents and Sources only |
| Insights | The same insights as the dashboard, for their own client |
| Sources | The source view of their own client only. An address their client never saw is 404 |
| Monitoring | Their client's monitoring page: coverage, sensors, decoys and delivery health |
| Incidents | The lists and incident pages, without Acknowledge and Resolve |
| Reports | The monitoring page ends with the client's report list, with Download on ready reports and no other control |
| Branding | The organization's name, colours and logo, as for staff |

The client page opens the monitoring page instead; onboarding and the destination pages return to the landing page. No add, edit, archive or invite control is shown, and there is no Usage page.

### What a portal user cannot do

- Change anything. Every API operation that is not a read answers 403 or 404 for a client viewer, on their own client and on any other.
- See another client. A read that names another client answers 404 or an empty list.
- Read their own client's destinations or routing (403). They see delivery health on the monitoring page instead.
- Request, retry or regenerate a report, or read the usage export.

**Provider destinations.** On the monitoring page, an organization-scope destination is shown to a client viewer by its type only (for example `slack`), not by the name the provider gave it. Client and site destinations keep their names.

**Their own API tokens.** A portal user can create and revoke API tokens for their own account. A token can do no more than its user, so these tokens are read-only too.

The console only hides controls. What keeps a portal user read-only is the API, which refuses every write from a client viewer. A portal user does not see **Operations**, which needs a role on a site.

## Reading the figures

- **Health is live.** Each figure is the state at the moment you ask. The health history records the changes, at most a minute late.
- **A waiting notice's age is the incident event's time**, not when the notice was queued. A replay of an old notice shows as `backlog` at once.
- **The thresholds** are 90 seconds and 15 minutes for a sensor's last report, 5 minutes for the oldest waiting delivery, and a 24-hour window for rejections.

## See also

- [Organization, Clients and Sites](Organization-Clients-and-Sites)
- [Notifications and Integrations](Notifications-and-Integrations)
- [Reports and Usage](Reports-and-Usage)
- [Troubleshooting](Troubleshooting)
- Repository docs: [monitoring.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/monitoring.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md)
