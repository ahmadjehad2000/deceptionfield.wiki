# Detections and Playbooks

Your own detections next to the built-in rules, and playbook packs that put a checklist and safe automation on the incidents they fit.

## Custom detections

A detection is a small YAML file, Sigma-like:

```yaml
id: smb-admin-spray
title: Admin accounts sprayed at an SMB decoy
severity: high
attack: [T1021.002, T1110.003]
why: One source tried admin-style accounts against an SMB decoy within ten minutes.
match:
  protocol: smb
  credential.user|in: [administrator, admin, root, sa, backup]
threshold: {count: 3, within: 10m, by: peer}
```

- **Fields** cover the protocol, action and outcome, the credential (user, domain, workstation, method), the client tool, a session's commands and exploit, the HTTP request, a decoy file's user and process, and the source's country, network, category, blocklists and whether it is internal.
- **Modifiers**: `contains`, `startswith`, `endswith`, `in`, `cidr`, `re`, `gte`, `lte`; `any:` for one of, `not:` for none of; a `threshold` per source or host.
- **In the console** (**Detections**, MSSP admin): write it, **Check** it (a mistake comes with its line), **Run backtest** over the last 7, 30 or 90 days of stored hits, then save. Nothing is raised by a backtest. MSSP analysts can read, check and backtest.
- **In Git**: `deceptionfield detections validate DIR` in CI (it needs no database), `detections sync DIR [--prune]` to load them (file-managed detections are read-only in the console), `detections export DIR`. Examples are in `examples/detections/`.
- The default worker runs them on new hits, never ingest, so a slow detection cannot slow intake. A regular expression that could backtrack badly is refused when saved; one that runs out of its 50 ms three times is turned off and recorded in the audit log.
- Their findings are stored as `custom-<id>` and become incidents like any other: notices, tickets, OCSF, STIX and reports.

See [Custom detections](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/detections.md).

## Playbook packs

Fourteen packs, version 1.0, by use case: ransomware early warning, AD lateral movement, credential theft and spraying, name poisoning, cloud key leaks, Kubernetes intrusion, web app attacks, AI agent misuse, insider data access, malware delivery, decoy tampering, document tokens, exposed-service scanning and cross-client campaigns.

- Each applies to the incidents of certain rules, techniques or custom detections, from a minimum severity.
- Its **steps** are a checklist on the incident, ticked per incident (recorded in the audit log).
- Its **actions** run once per incident: raise severity, notify a destination, call a signed webhook, open a PSA ticket, tag, add a note, acknowledge low-severity noise, or quiet repeat notices for some hours. They are rate-limited per client. **No action touches a client's systems**: nothing blocks at a firewall, disables an account or isolates a host.
- Turn a pack on in **Playbooks** (MSSP admin) for every client or one, and try it in **dry run** first: it writes what it would have done.

See [Playbook packs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/playbook-packs.md).

## See also

- [Incidents and Response](Incidents-and-Response)
- [Notifications and Integrations](Notifications-and-Integrations)
- [Investigation and Insights](Investigation-and-Insights)
