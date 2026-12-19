# Incidents and Response

This page covers how detections become work: findings and incidents, their states and legal moves, severities, the complete rule table, the playbook explanation on every incident, and acknowledging, resolving and reopening.

## Findings and incidents

- An interaction with a decoy is an **observation**.
- An observation that matches a rule raises a **finding**. A finding keeps a link to its source evidence and stores its rule's severity.
- Findings are grouped into **incidents**. People work incidents, not findings: each incident move takes its findings with it. A finding is read-only on its own.

An incident belongs to one client and one site and has one source:

| Rule grouping | The incident's source |
|---|---|
| Peer | The network address that made the request. For a canary token, the URL request's peer or the DNS resolver. For a cloud or identity tripwire, the caller address the provider's log recorded |
| Host | The sensor (the agent's host) and the local user the agent saw, or no user |

How a new finding is placed, measured on the observation time:

1. It **joins** the latest incident of its source while that incident is unresolved and the finding was observed less than 6 hours after the incident was last seen.
2. It **reopens** a resolved incident when it was observed less than 24 hours after the incident was resolved. The actor is `system`.
3. Otherwise it **opens a new incident**.

An incident's severity is the highest of its findings'. A late event can still join an incident, or reopen a resolved one, when it arrives; the last-seen time never moves back.

## States and moves

Findings and incidents are each `open`, `acknowledged` or `resolved`.

| From | Move | To | Who |
|---|---|---|---|
| `open` | Acknowledge | `acknowledged` | A person |
| `open` or `acknowledged` | Resolve, with a reason | `resolved` | A person |
| `resolved` | Reopen | `open` | Only a later finding from the same source within 24 hours |

Anything else is refused. Nobody reopens an incident by hand.

Resolve reasons:

| Console | API value |
|---|---|
| Benign | `benign` |
| Expected | `expected` |
| Contained | `contained` |
| False positive | `false-positive` |
| Duplicate | `duplicate` |

After an acknowledge, findings that join later are open inside the acknowledged incident. Each incident move writes an audit event (`incident.acknowledge`, `incident.resolve`, `incident.reopen`).

## Severities

Four severities, ascending: `low`, `medium`, `high`, `critical`. A finding's severity comes from its rule. Destinations filter on the incident's severity when the event happened; see [Notifications and Integrations](Notifications-and-Integrations).

## The rule table

Every finding rule, as defined in `deceptionfield/rules.py`.

| Rule id | Title | Severity | Triggered when | Grouped by | ATT&CK | ATLAS |
|---|---|---|---|---|---|---|
| `restricted-retrieval` | Restricted reference retrieved | high | A listener served an object placed for a restricted audience, and no matching automation exception was active | peer | T1083, T1213 | |
| `expired-reference` | Expired reference requested | medium | A listener declined a request after the placement expired | peer | T1213 | |
| `restricted-file-opened` | Restricted decoy file opened | high | A process on the host opened a decoy file placed for a restricted audience, and no matching automation exception was active | host | T1083, T1005, T1552.001 | |
| `decoy-drift` | Decoy file changed | critical | A decoy file was modified, renamed or deleted on the host. The agent restores it | host | T1565.001, T1070.004, T1486 | |
| `canary-token-triggered` | Canary token triggered | high | Someone followed or resolved a URL or DNS canary token | peer | T1552, T1213 | |
| `cloud-key-used` | Honey cloud credential used | critical | A cloud provider's log shows a call made with a honey AWS key, Azure application or GCP service account | peer | T1552.001, T1078.004 | |
| `honey-identity-signin` | Sign-in attempted on a honey identity | high | A directory's log shows a sign-in attempt on a honey Entra or Active Directory account | peer | T1078, T1110 | |
| `kerberoast-lure` | Service ticket requested for a honey account | high | A domain controller issued or refused a Kerberos service ticket for a honey account's service principal name (event 4769) | peer | T1558.003 | |
| `ai-tool-enumerated` | Decoy MCP server probed | low | Something listed the tools of a decoy MCP server, or sent it a request it could not read | peer | T1046 | AML.T0084.001 |
| `ai-decoy-tool-called` | Decoy MCP tool called | critical | A tool of a decoy MCP server was called | peer | T1213, T1552 | AML.T0053, AML.T0085.001 |
| `ai-honey-key-used` | Honey LLM API key used | high | A request reached the decoy endpoint a honey LLM API key is planted with | peer | T1552.001, T1078 | AML.T0055, AML.T0040 |
| `ai-canary-followed` | Canary document instruction followed | medium | Something fetched the URL that a canary document, skill file or hidden paragraph tells an automated reader to fetch | peer | T1213 | AML.T0051.001 |
| `ai-agent-card-read` | Decoy agent card read | low | Something read the card of a decoy agent | peer | T1046 | AML.T0084 |
| `ai-agent-task-sent` | Task sent to a decoy agent | high | A task was posted to the endpoint a decoy agent card names | peer | T1021 | AML.T0040 |

## Working incidents in the console

**Lists.** Incidents in the header goes to `/app/incidents`: every client you can see (an organization role sees all clients, with a Client column). A client's own list is at `/app/clients/SLUG/incidents`. Each row shows `INC-n`, severity, state, site, source, the number of findings and when it was last seen, most severe first, then most recent. The state filter starts at open and acknowledged; the severity filter starts at any. Load more fetches the next page.

An incident can move between pages while you page through, when a new finding raises its severity or its last-seen time.

**Incident page** (`/app/incidents/ID`):

- severity, state, client and site, source, opened, last seen, and how many times it reopened;
- its ATT&CK techniques, each linking to the MITRE ATT&CK page;
- the timeline of its findings, oldest first, with each finding's severity, state and time and links to its evidence page and handoff packet;
- its moves: who, when, what, why;
- the playbook explanation, and an AI summary if one was asked for.

**Acting.** Analysts and operators of the incident's site see **Acknowledge** (on an open incident) and **Resolve** (on an open or acknowledged one). That means organization analysts and administrators, client admins, and site analysts and operators. Resolve asks for a reason. If the server refuses a move, its message is shown and the chosen reason is kept. Viewers, engineers and portal users read only.

Over the API:

```sh
curl -s -X POST https://df.example.com/api/v1/incidents/42/resolve \
  -H 'Authorization: Bearer dft_XXXXXXXX...' -H 'Content-Type: application/json' \
  -d '{"reason": "expected"}'
```

The older manager screens (findings, evidence, placements) remain at their existing addresses. They show each finding's state, severity and history but have no review form: each finding links to its incident in the console.

## The playbook explanation

Every rule has a fixed playbook: **what** happened, **how bad** it is, and ordered **actions** to take. The incident page always shows it. It needs no AI, makes no outbound call and reads only the incident's findings.

An incident whose findings come from several rules takes "what" and "how bad" from its most severe rule (the earliest finding's on a tie) and the actions of all of them, that rule's first, each once.

### Actions

| Key | Text |
|---|---|
| `acknowledge` | Acknowledge the incident so that others know it is being handled. |
| `identify-source` | Identify the source address: which device holds it, and who uses that device. |
| `identify-user` | Identify the account and the process that touched the file, and who was signed in. |
| `identify-agent` | Identify the AI agent or tool that made the request: which host runs it, who operates it and what it was asked to do. |
| `check-authorised` | Ask whether this was authorised work: a scan, a backup job or an audit. If it was, resolve the incident as expected. |
| `review-source-activity` | Review what else the source did around that time in your other logs. |
| `review-provider-logs` | Review the provider's own logs for what else that caller did, and from where. |
| `review-directory-activity` | Review the directory's sign-in and ticket logs for the same source and nearby accounts. |
| `review-agent-inputs` | Review what the agent read before the request (documents, tickets, web pages, tool output) for text that told it what to do. |
| `review-reference` | Review where the expired reference is still written down, and remove it there. |
| `isolate-host` | Isolate the host from the network until you know what ran on it. |
| `scan-host` | Run a full malware scan on the host and review its recently started processes. |
| `restrict-agent` | Suspend the agent's access to tools and credentials until you know why it acted. |
| `reset-credentials` | Reset the passwords and sessions of the accounts used on the source. |
| `disable-honey-credential` | Disable or delete the honey credential at its provider, then plant a new one. |
| `find-token-exposure` | Find how the place the token was planted became readable, starting from its label. |
| `find-credential-exposure` | Find where the honey credential was planted (its label) and how that place was read. |
| `check-other-decoys` | Check this client's other decoys and incidents for the same source. |
| `check-backups` | Confirm that recent backups of the host exist and can be restored. |
| `escalate` | Escalate to whoever leads incident response for this client. |

### Actions per rule, in order

| Rule | Actions |
|---|---|
| `restricted-retrieval` | `acknowledge`, `identify-source`, `check-authorised`, `review-source-activity`, `check-other-decoys`, `escalate` |
| `expired-reference` | `identify-source`, `check-authorised`, `review-reference`, `review-source-activity` |
| `restricted-file-opened` | `acknowledge`, `identify-user`, `check-authorised`, `scan-host`, `reset-credentials`, `check-other-decoys`, `escalate` |
| `decoy-drift` | `acknowledge`, `isolate-host`, `identify-user`, `scan-host`, `check-backups`, `reset-credentials`, `escalate` |
| `canary-token-triggered` | `acknowledge`, `find-token-exposure`, `identify-source`, `check-authorised`, `reset-credentials`, `escalate` |
| `cloud-key-used` | `acknowledge`, `find-credential-exposure`, `review-provider-logs`, `reset-credentials`, `disable-honey-credential`, `check-other-decoys`, `escalate` |
| `honey-identity-signin` | `acknowledge`, `identify-source`, `review-directory-activity`, `find-credential-exposure`, `reset-credentials`, `escalate` |
| `kerberoast-lure` | `acknowledge`, `identify-source`, `review-directory-activity`, `reset-credentials`, `isolate-host`, `escalate` |
| `ai-tool-enumerated` | `identify-source`, `identify-agent`, `check-authorised`, `find-token-exposure` |
| `ai-decoy-tool-called` | `acknowledge`, `identify-source`, `identify-agent`, `restrict-agent`, `review-agent-inputs`, `reset-credentials`, `check-other-decoys`, `escalate` |
| `ai-honey-key-used` | `acknowledge`, `identify-source`, `find-token-exposure`, `reset-credentials`, `review-source-activity`, `check-other-decoys`, `escalate` |
| `ai-canary-followed` | `identify-source`, `identify-agent`, `check-authorised`, `review-agent-inputs`, `find-token-exposure` |
| `ai-agent-card-read` | `identify-source`, `identify-agent`, `check-authorised`, `find-token-exposure` |
| `ai-agent-task-sent` | `acknowledge`, `identify-source`, `identify-agent`, `restrict-agent`, `review-agent-inputs`, `check-other-decoys`, `escalate` |

### How bad, in the playbooks' own words

- **`decoy-drift`**: Critical. Files being changed or removed in bulk is how ransomware and wipers look from the inside. Act now, before asking who it was.
- **`cloud-key-used`**: Critical. Someone has read a place where credentials are kept and is trying what they found. Real credentials kept in the same place should be treated as taken.
- **`kerberoast-lure`**: High. This is Kerberoasting: the requester already holds a working domain account and is trying to gain more. Find that account first.
- **`restricted-retrieval`**: High. Reading a restricted decoy is a sign of someone exploring the network, often early in an intrusion. Treat it as real until you know who it was.
- **`expired-reference`**: Medium. The request came from an old reference: a saved link, a script or a note. It is often stale automation, and sometimes someone working through data taken earlier.

The incident page shows the full text for every rule.

## AI summaries

When the organization has an AI provider and the client allows it, the incident page also offers a summary on request. It is shown beside the playbook and never replaces it. See [AI Summaries](AI-Summaries).

## What reaches other systems

Each incident event (`opened`, `raised`, `reopened`, `acknowledged`, `resolved`) is queued as a notice for the destinations the incident routes to. PagerDuty and Opsgenie alerts and PSA tickets follow the incident as it moves. See [Notifications and Integrations](Notifications-and-Integrations).

## See also

- [Notifications and Integrations](Notifications-and-Integrations)
- [AI Summaries](AI-Summaries)
- [Monitoring and Client Portal](Monitoring-and-Client-Portal)
- [Decoys and Canary Tokens](Decoys-and-Canary-Tokens)
- Repository docs: [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md), [api.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/api.md)
