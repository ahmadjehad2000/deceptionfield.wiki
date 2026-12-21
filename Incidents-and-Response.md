# Incidents and Response

This page covers how detections become work: findings and incidents, their states and legal moves, severities, the complete rule table, the playbook explanation on every incident, and working incidents as a team: assigning, notes, marking a source as expected, acknowledging, resolving and reopening.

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
| `resolved` | Reopen | `open` | A person, or a later finding from the same source within 24 hours |

Anything else is refused. Each move takes the incident's findings with it.

Resolve reasons:

| Console | API value |
|---|---|
| Benign | `benign` |
| Expected | `expected` |
| Contained | `contained` |
| False positive | `false-positive` |
| Duplicate | `duplicate` |

After an acknowledge, findings that join later are open inside the acknowledged incident. Each incident move writes an audit event (`incident.acknowledge`, `incident.resolve`, `incident.reopen`), and so do assignments and notes (`incident.assign`, `incident.note`).

## Severities

Four severities, ascending: `low`, `medium`, `high`, `critical`. A finding's severity comes from its rule. Destinations filter on the incident's severity when the event happened; see [Notifications and Integrations](Notifications-and-Integrations).

## The rule table

Every built-in finding rule, as defined in `deceptionfield/rules.py`: 33 in 0.2.4rc2. Your own [custom detections](Detections-and-Playbooks) add rules named `custom-<id>`, which read like built-in ones everywhere.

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
| `decoy-credential-tried` | Sign-in tried on a decoy | high | A client tried to sign in to a decoy: HTTP Basic authentication, a posted sign-in form, or the sign-in of a protocol decoy (FTP, Telnet, Redis, LDAP, MSSQL, MySQL, VNC, SNMP) | peer | T1110, T1078 | |
| `decoy-service-data` | Data sent to a decoy service | low | A client connected to a decoy service and sent data to it | peer | T1046 | |
| `decoy-lateral-movement` | Domain sign-in on a decoy server | critical | A client signed in to a decoy SMB, RDP, LDAP or SQL Server with a Windows domain account (NTLM) | peer | T1021.002, T1021.001, T1550.002 | |
| `decoy-exploit-attempt` | Exploit attempted on a decoy | critical | A client sent a decoy the commands of a known attack: writing a file through Redis, pointing it at a rogue master, loading a module, or reading and writing files through SQL | peer | T1190, T1210 | |
| `password-spray-detected` | Password spray seen on decoys | high | The same password was tried against at least five user names on this client's decoys within a day, or on decoys of at least three clients: one password against many accounts is a spray | peer | T1110.003 | |
| `breadcrumb-followed` | Planted credential used on a decoy | critical | A client signed in to a decoy with a credential that exists only where it was planted: a breadcrumb on a host, or a honey account | peer | T1552.001, T1021 | |
| `payload-retrieved` | Intruder's payload retrieved | high | A client in a decoy asked it to download a file | peer | T1105 | |
| `web-honey-cookie-tampered` | Honey cookie tampered with | high | A request came back to a web application with its honey cookie changed: from not an administrator to one, or debugging switched on | peer | T1190 | |
| `web-decoy-route-hit` | Decoy web route requested | medium | A web application was asked for a path it does not have and that only an intruder or a scanner looks for: an environment file, a Git config, a database admin page, a backup | peer | T1595.003 | |
| `web-honey-field-filled` | Hidden form field filled in | low | A form was sent with a field filled in that no person sees: a bot or a script filled in every field it found | peer | T1595 | |
| `name-poisoning-detected` | Name poisoning on the LAN | high | A host answered an LLMNR, NetBIOS or mDNS lookup for a name that does not exist | peer | T1557.001 | |
| `decoy-host-contacted` | Decoy host contacted | medium | Something asked the LAN for, or connected to, an address an agent claims as a decoy host | peer | T1046, T1018 | |
| `printer-probed` | Decoy printer probed | medium | A client spoke the Internet Printing Protocol to a decoy printer: it asked what the printer is, or sent it a job | peer | T1120, T1046 | |
| `medical-device-probed` | Decoy medical system probed | high | A client spoke DICOM or HL7 to a decoy imaging archive or hospital interface engine. Only names of services are kept, never patient data | peer | T1046, T1213 | |
| `ai-api-prompt-captured` | Prompt sent to a decoy AI server | medium | A client sent a prompt or a workflow to a decoy model server (Ollama, an OpenAI-compatible server or ComfyUI). The prompt's text is kept only with research capture | peer | T1496 | AML.T0040, AML.T0034 |
| `kube-api-probed` | Decoy Kubernetes API probed | medium | A client spoke to a decoy Kubernetes API server, which nothing legitimate is configured to use | peer | T1613 | |
| `doc-token-opened` | Decoy document opened | high | A decoy document planted where nobody has a reason to open it was opened: Word or Excel loaded its linked picture, or a PDF reader followed its open action | peer | T1213, T1005 | |
| `k8s-honey-credential-used` | Honey Kubernetes credential used | critical | A client used the bait token of a planted kubeconfig against its decoy Kubernetes API | peer | T1552.007, T1078 | |
| `email-token-received` | Mail sent to a honey address | medium | Mail arrived for an address planted where only an intruder would find it: a contact list, a mailbox export, a configuration file | peer | T1114, T1589.002 | |

## Working incidents in the console

**Lists.** Incidents in the header goes to `/app/incidents`: every client you can see (an organization role sees all clients, with a Client column). A client's own list is at `/app/clients/SLUG/incidents`. Each row shows `INC-n`, severity, state, site, source, the assignee, the number of findings and when it was last seen, most severe first, then most recent. The state filter starts at open and acknowledged; the severity filter starts at any; **Assigned** filters to me, to nobody or anyone. Load more fetches the next page.

An incident can move between pages while you page through, when a new finding raises its severity or its last-seen time.

**Incident page** (`/app/incidents/ID`):

- severity, state, client and site, the assignee, source (with its [enrichment](Investigation-and-Insights): country, city, network, Tor or hosting, blocklists, reverse DNS, and a link to the source's page), opened, last seen, and how many times it reopened;
- its ATT&CK techniques, each shown with its name (for example `T1021.002 SMB/Windows Admin Shares`) and linking to the MITRE ATT&CK page;
- the timeline of its findings, oldest first, with each finding's severity, state and time, and its **Evidence**;
- its moves and its notes;
- the playbook explanation, the **Playbook** panel of any [playbook pack](Detections-and-Playbooks#playbook-packs) that applies, and an AI summary if one was asked for.

**Evidence.** Each finding's Evidence button opens, in place, what the finding was raised on: the time, the decoy or token, what was done to it, the source address and what it does and does not establish. A protocol decoy shows the user, domain, workstation and client tool; a research shell offers its [session replay](Sharing-Replay-and-Campaigns#session-replay). An MSSP admin gets **Reveal password** for a cleartext a research sensor captured, and **Download pcapng** and **Show transcript** for a [packet capture](Packet-Capture); each is recorded in the audit log. **Download handoff packet** saves the evidence with the finding's review history as one JSON file.

**Acting.** Analysts and operators of the incident's site see **Acknowledge** (on an open incident), **Resolve** (on an open or acknowledged one) and **Reopen** (on a resolved one). That means organization analysts and administrators, client admins, and site analysts and operators. Resolve asks for a reason. If the server refuses a move, its message is shown and the chosen reason is kept. Viewers, engineers and portal users read only.

**Assignment.** Analysts and operators give an incident to anyone who can act on its site, or take it themselves (**Take it**). Every change is audited and listed in the notes.

**Notes.** Analysts and operators add a note of up to 4000 characters for the next analyst. Every reader of the incident sees the notes, oldest first, together with assignments, sources marked as expected and the notes playbook packs add. The handoff packet carries them.

**Mark source as expected.** For a network source, such as a scanner or an audit, an analyst marks the address as expected on the incident's site (or, as a client admin or an MSSP role, on every site of the client) for 24 hours, 7 days, 30 days or until withdrawn, with a reason. The incident is resolved as Expected, and until the mark ends that address raises no finding there; its observations are kept. The client page lists the marks under **Expected sources**, where they are withdrawn, and an incident whose source is under a mark shows it with **Withdraw**. A source that reached the decoys only through a proxy cannot be marked.

Over the API:

```sh
curl -s -X POST https://df.example.com/api/v1/incidents/42/resolve \
  -H 'Authorization: Bearer dft_XXXXXXXX...' -H 'Content-Type: application/json' \
  -d '{"reason": "expected"}'
```

Assignment, notes and expected sources have their own routes (`.../assign`, `.../notes`, `.../expected`); see [API and MCP](API-and-MCP).

Findings, observations and placements at the sensor level are under **Operations** in the console (`/app/ops`). The manager's older server-rendered screens are gone; their addresses redirect there.

## The playbook explanation

Every rule has a fixed playbook: **what** happened, **how bad** it is, and ordered **actions** to take. The incident page always shows it. It needs no AI, makes no outbound call and reads only the incident's findings.

An incident whose findings come from several rules takes "what" and "how bad" from its most severe rule (the earliest finding's on a tie) and the actions of all of them, that rule's first, each once.

### Actions

| Key | Text |
|---|---|
| `identify-source` | Identify the source address: which device holds it, and who uses that device. |
| `identify-user` | Identify the account and the process that touched the file, and who was signed in. |
| `check-authorised` | Ask whether this was authorised work: a scan, a backup job or an audit. If it was, resolve the incident as expected. |
| `review-source-activity` | Review what else the source did around that time in your other logs. |
| `isolate-host` | Isolate the host from the network until you know what ran on it. |
| `scan-host` | Run a full malware scan on the host and review its recently started processes. |
| `reset-credentials` | Reset the passwords and sessions of the accounts used on the source. |
| `check-other-decoys` | Check this client's other decoys and incidents for the same source. |
| `check-backups` | Confirm that recent backups of the host exist and can be restored. |
| `find-token-exposure` | Find how the place the token was planted became readable, starting from its label. |
| `review-reference` | Review where the expired reference is still written down, and remove it there. |
| `escalate` | Escalate to whoever leads incident response for this client. |
| `acknowledge` | Acknowledge the incident so that others know it is being handled. |
| `disable-honey-credential` | Disable or delete the honey credential at its provider, then plant a new one. |
| `review-provider-logs` | Review the provider's own logs for what else that caller did, and from where. |
| `find-credential-exposure` | Find where the honey credential was planted (its label) and how that place was read. |
| `identify-agent` | Identify the AI agent or tool that made the request: which host runs it, who operates it and what it was asked to do. |
| `review-agent-inputs` | Review what the agent read before the request (documents, tickets, web pages, tool output) for text that told it what to do. |
| `restrict-agent` | Suspend the agent's access to tools and credentials until you know why it acted. |
| `review-directory-activity` | Review the directory's sign-in and ticket logs for the same source and nearby accounts. |
| `investigate-account` | Treat the account named as compromised: reset its password, revoke its sessions and review where else it signed in. |
| `investigate-workstation` | Investigate the workstation the sign-in came from: who was logged on and what ran there. |
| `find-breadcrumb-host` | Find the host or store the planted credential was taken from (the evidence names it) and investigate it as compromised. |
| `block-source` | Block the source address at the network edge while you investigate. |
| `review-service-exposure` | Check that no real service of the same kind is reachable the way the decoy was, and that it requires authentication. |
| `block-payload-indicators` | Block the payload's download URL and the addresses and domains it names at the network edge and in DNS, and search your hosts for its hashes. |
| `disable-name-fallback` | Turn off LLMNR and NetBIOS over TCP/IP on Windows hosts (Group Policy), and mDNS where nothing needs it: they let any host on the LAN answer for a name DNS lacks. |
| `reset-recent-ntlm` | Treat the NTLM credentials of accounts that signed in from this LAN since the poisoner appeared as captured: reset them, starting with administrators and service accounts. |

### Actions per rule, in order

| Rule | Actions |
|---|---|
| `restricted-retrieval` | `acknowledge`, `identify-source`, `check-authorised`, `review-source-activity`, `check-other-decoys`, `escalate` |
| `expired-reference` | `identify-source`, `check-authorised`, `review-reference`, `review-source-activity` |
| `restricted-file-opened` | `acknowledge`, `identify-user`, `check-authorised`, `scan-host`, `reset-credentials`, `check-other-decoys`, `escalate` |
| `decoy-drift` | `acknowledge`, `isolate-host`, `identify-user`, `scan-host`, `check-backups`, `reset-credentials`, `escalate` |
| `decoy-credential-tried` | `acknowledge`, `identify-source`, `check-authorised`, `review-source-activity`, `reset-credentials`, `check-other-decoys`, `escalate` |
| `decoy-service-data` | `identify-source`, `check-authorised`, `review-source-activity`, `check-other-decoys` |
| `decoy-lateral-movement` | `acknowledge`, `investigate-account`, `investigate-workstation`, `identify-source`, `isolate-host`, `check-other-decoys`, `escalate` |
| `decoy-exploit-attempt` | `acknowledge`, `identify-source`, `block-source`, `review-service-exposure`, `check-other-decoys`, `escalate` |
| `password-spray-detected` | `acknowledge`, `identify-source`, `block-source`, `reset-credentials`, `review-directory-activity`, `escalate` |
| `breadcrumb-followed` | `acknowledge`, `find-breadcrumb-host`, `isolate-host`, `identify-source`, `check-other-decoys`, `escalate` |
| `payload-retrieved` | `identify-source`, `block-payload-indicators`, `review-source-activity`, `check-other-decoys` |
| `web-honey-cookie-tampered` | `acknowledge`, `identify-source`, `check-authorised`, `review-source-activity`, `block-source`, `escalate` |
| `web-decoy-route-hit` | `identify-source`, `check-authorised`, `review-source-activity`, `block-source` |
| `web-honey-field-filled` | `identify-source`, `review-source-activity`, `block-source` |
| `name-poisoning-detected` | `acknowledge`, `identify-source`, `isolate-host`, `reset-recent-ntlm`, `disable-name-fallback`, `escalate` |
| `decoy-host-contacted` | `identify-source`, `check-authorised`, `review-source-activity`, `check-other-decoys` |
| `printer-probed` | `identify-source`, `check-authorised`, `review-source-activity`, `check-other-decoys` |
| `medical-device-probed` | `acknowledge`, `identify-source`, `check-authorised`, `review-source-activity`, `block-source`, `escalate` |
| `ai-api-prompt-captured` | `identify-source`, `check-authorised`, `review-source-activity`, `block-source` |
| `kube-api-probed` | `identify-source`, `check-authorised`, `find-token-exposure`, `review-source-activity`, `check-other-decoys` |
| `doc-token-opened` | `identify-source`, `find-token-exposure`, `check-authorised`, `review-source-activity`, `check-other-decoys` |
| `k8s-honey-credential-used` | `identify-source`, `find-breadcrumb-host`, `find-token-exposure`, `review-source-activity`, `escalate` |
| `email-token-received` | `find-token-exposure`, `review-source-activity`, `check-other-decoys` |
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
- [Detections and Playbooks](Detections-and-Playbooks)
- [Investigation and Insights](Investigation-and-Insights)
- Repository docs: [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md), [api.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/api.md)
