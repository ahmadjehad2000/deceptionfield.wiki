# Sharing, Replay and Campaigns

How what the decoys saw leaves the manager, how to watch an intruder's session again, and how one actor shows across clients. New in 0.2.4.

## Pull-only feeds

Nothing is pushed anywhere. A firewall, MISP, Suricata or Prometheus fetches a URL with a **feed token** (Settings, Threat intel, Feed tokens), which reads these exports and nothing else. A firewall that can only do HTTP Basic sends the token as the password.

| Export | URL |
|---|---|
| Firewall blocklists (Palo Alto EDL, FortiGate, pfSense) | `/api/v1/feeds/blocklist/<name>.txt` (also `.csv`, `.json`) |
| MISP feed | `/api/v1/feeds/misp/` (`manifest.json`, `hashes.csv`, events) |
| Suricata and Snort rules | `/api/v1/feeds/suricata.rules` |
| Prometheus metrics | `/api/v1/feeds/metrics`, with a Grafana dashboard in `deploy/grafana/` |

Exports never list private, documentation, the manager's own, trusted-proxy or expected addresses, nor anything under **Never list these addresses**, and never name a client. Define blocklists (clients, lowest severity, days, size) in **Settings, Threat intel**; the MISP feed's severity, days and TLP tag and the Suricata rules' severity, days and first sid are set there too. Besides a feed token, a session or token of an MSSP admin or analyst can read the feeds. Setup for each product: [Feeds](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/feeds.md).

A token hit through a trusted proxy (the bundled Caddy and tunnel, and those under **Settings, Reachability, Trusted proxies**) is credited to the caller, and the proxy itself is never listed. A hit through a proxy you have not listed there is credited to the proxy: if your own proxy has a public address, add it to **Trusted proxies** before you point a firewall at a blocklist.

## Microsoft Sentinel

A `sentinel` destination writes notices and records to a Log Analytics custom table (`DeceptionfieldEvents_CL`) through the Logs Ingestion API: a data collection endpoint and rule, and an app registration with a client secret and the Monitoring Metrics Publisher role on the rule. Add the profile in **Settings, Destinations** (`tenant_id`, `client_id`, the client secret, `dce_url`, `dcr_id`), then a destination at organization, client or site scope. Steps and a KQL starter: [Notifications](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md#microsoft-sentinel). `scripts/azure-sentinel-setup.sh RESOURCE_GROUP WORKSPACE` in the repository creates the endpoint, the table, the rule and the app with the az CLI, prints the `[destination_profiles.sentinel]` table for `manager.toml` and writes the app's secret to `sentinel.secret`. Tested against a fake of Azure; the check against Azure itself is a [runbook](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/verification.md#azure-ver-010).

## Session replay

When a research Telnet shell lets an intruder in, or Cowrie takes an SSH session, the session is recorded as a terminal saw it (Cowrie: the typing only) with passwords redacted. The finding's evidence plays it back with a speed control, and **Download .cast** gives an asciinema recording. Turn it off with Settings, Capture and research, Record sessions for replay. See [Session replay](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/session-replay.md).

## Campaigns

**Campaigns** (`/app/campaigns`, MSSP admins and analysts) groups sources across every client that used the same client tool (its fingerprint) or tried the same password (compared by keyed digest, never as text). A tool or password shared by too many sources (500 by default) links nothing and is listed as common. The window (30 days) and the thresholds are in **Settings, Threat intel**. The demo has a campaign across both demo clients. See [Campaigns](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/campaigns.md).

## See also

- [Investigation and Insights](Investigation-and-Insights)
- [Notifications and Integrations](Notifications-and-Integrations)
