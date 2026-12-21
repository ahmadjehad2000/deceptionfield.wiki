# Investigation and Insights

What 0.2.4 adds for the analyst: who is behind an address, everything one address did across every client, and the trends across them. Each has its own page in the repository's docs; this page says what each is for and where to find it.

## Source enrichment

The `enrich-worker` service, on by default, downloads open data into `$DF_HOME/enrich` and profiles every source address locally:

- country and city from DB-IP Lite (CC BY 4.0; the console credits it where it shows a location), and the network from IPtoASN;
- whether the address is hosting, a Tor exit or something else;
- which open blocklists list it: abuse.ch Feodo Tracker, CINS Army, blocklist.de, Emerging Threats and the Tor exit list. Spamhaus DROP is available but off, because its terms grant no licence.

**No source address is sent to any lookup service.** Reverse DNS is the one lookup that reaches the outside, and it goes only through the fetch worker's Tor, so it needs the `fetch` profile. An internal address is matched to the agent host that reports it as its own: that host is the one to look at.

Turn it off, or choose the location detail and the feeds, in **Settings, Enrichment** (or `[enrich]` in `manager.toml`). See [Source enrichment](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/enrichment.md).

## Sources

**Sources** in the console lists every address the decoys saw, ranked by incidents and hits, with filters by client, country, network and blocklist. A source's page shows, across every client:

- where it is, its network and the blocklists that list it;
- its activity per client and per day, its incidents and the ATT&CK techniques they reached;
- the decoys it touched, the user names it tried (never the passwords), its tools and the payloads it fetched;
- related sources: the same password fingerprint, the same tool, the same /24 or the same network.

This is the MSSP's best cross-client signal: one address at three clients is one campaign. To group *different* addresses that share a tool or a password, see [Campaigns](Sharing-Replay-and-Campaigns#campaigns). A client's own people see only their own client's activity, and an address their client never saw does not exist for them. See [Sources](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/sources.md).

## Insights

The dashboard opens with insights for the last 24 hours, 7, 30 or 90 days, for all clients or one: headline figures against the period before, findings over time by severity, an ATT&CK heat map, the kill chain, top sources, decoys and user names, a world map, hour-of-week activity, the share of sources no blocklist knows, new and returning sources, and cross-client campaigns. Clients see the same for their own client in the portal. Every chart has a table view. See [Insights](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/insights.md).

## See also

- [Detections and Playbooks](Detections-and-Playbooks)
- [Incidents and Response](Incidents-and-Response)
- [Monitoring and Client Portal](Monitoring-and-Client-Portal)
- [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns)
