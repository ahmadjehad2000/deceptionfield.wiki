# Decoys and Canary Tokens

This page covers what you plant: the decoy plan, network decoys and file decoys served by sensors and agents, and URL and DNS canary tokens for places no agent can go. It also says exactly what a hit records.

## The decoy plan

Each client has a decoy plan: the set of decoys its sensors and agents serve. The onboarding wizard suggests one from a template for the client's industry and lists it on its Install step, where **Review the decoys** opens it. Later it is under **Decoys, Edit the plan** on the client.

- Until a plan is saved, the plan is the template for the industry. Template text reads like an internal document and holds no real data or working secrets.
- Every template includes the paths scanners ask web servers for first, `/.env` and `/.git/config`. A plan saved before 0.2.4rc2 keeps its items: add them to it by hand if you want them.
- A plan has 1 to 20 items with unique ids, and at most 100,000 characters as JSON.
- A saved plan does not change when the profile does.
- **Saving a plan deploys nothing.** Decoys reach a host when an agent enrols or a Docker sensor is deployed; see [Deploying Agents and Sensors](Deploying-Agents-and-Sensors).

The client's **profile** (industry, size and environment) drives the template and the coverage map:

| Field | Values |
|---|---|
| `industry` | `healthcare`, `finance`, `legal`, `manufacturing`, `education`, `technology`, `other` |
| `size` | `1-10`, `11-50`, `51-250`, `251+` |
| `environment` | Any of `windows-ad`, `m365`, `google-workspace`, `aws`, `azure`, `gcp`, `rmm`, `ai-tools` |

Client admins and organization administrators edit the profile and the plan. Anyone with a role on the client can read them.

### Plan items

| | Network item | Decoy file (endpoint item) |
|---|---|---|
| `surface` | `network` | `endpoint` |
| Addressed by | `path`: `/` then up to 96 letters, digits, `/`, `.`, `_` or `-`, with no `.` or `..` segment and no `//` (so `/.env` and `/.git/config` are fine) | `filename` and `location` (`documents` or `shared`) |
| `title` | 1 to 120 characters | the same |
| `text` | 1 to 8192 characters | the same |
| `audience` | `restricted` or `public` | the same |

A decoy file's name is 1 to 80 letters, digits, spaces, dots, dashes or underscores, starting with a letter or digit, with no `..`, no trailing dot or space and no Windows reserved name. Names are unique within a location, ignoring case.

The plan step can show a reason beside each item. The order comes from the template.

## Network decoys

A sensor or an agent serves the plan's network items over HTTP on port 18721 by default, and records each request.

- The agent answers `GET` and `HEAD` only (405 otherwise, with no event) and also serves TCP banners. Each listener allows at most 256 concurrent connections.
- The Docker sensor's listeners support `http`, `https`, `tcp` and `ssh`. SSH is relayed to the optional Cowrie decoy in its own isolated network; see [Operations Runbook](Operations-Runbook).
- Both also serve the 30 protocol decoys (SMB, Remote Desktop, LDAP, SQL Server, databases, the Kubernetes and Docker APIs, mail, printers, medical systems, fake AI model servers and more). An agent running as root or administrator can claim decoy hosts on Linux, macOS and Windows, and every agent can watch for name poisoners: see [Lateral Movement and Research](Lateral-Movement-and-Research).
- **An agent serves the web decoy over HTTPS too** (`protocol: https`, from 0.2.5), with a certificate of its own that survives restarts, or yours: `tls/own/LISTENER.crt` and `.key` in the agent's state folder, read again when certbot renews them. See [A web decoy over HTTPS](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/protocol-decoys.md#a-web-decoy-over-https).
- A `tcp`, `http` or `https` listener on an agent can be a tarpit (`tarpit: true`), which holds scanners instead of answering.

What raises a finding:

| What happened | Rule | Severity |
|---|---|---|
| The listener served an object placed for a restricted audience, and no automation exception matched | `restricted-retrieval` | high |
| A request arrived after the placement had expired, and the listener declined it | `expired-reference` | medium |

A request for a public item is recorded as an observation and raises no finding.

Advanced placements (several listeners, protocol decoys, expiry, exceptions) are written as YAML: in the console under **Operations, Deployments** (preview, then apply), or as a workspace file on the host applied with `validate`, `plan` and `apply`; see [Command-Line Reference](Command-Line-Reference).

## File decoys

An agent in endpoint mode places the plan's decoy files on the host. It reports changes, renames and deletions on every platform (`decoy-drift`, critical), and opens on Linux, Windows and macOS 13 or later (`restricted-file-opened`, high). It can also plant [breadcrumbs](Lateral-Movement-and-Research#breadcrumbs) that lead to a protocol decoy. Locations, per-OS capabilities and what the agent changes on Windows are in [Deploying Agents and Sensors](Deploying-Agents-and-Sensors).

A file event carries the actor: the local user, process and pid, as far as the OS reports them; on Linux that includes people of LDAP, Active Directory and Google OS Login. The alert names the file too. It never contains file contents.

## Canary tokens

A canary token is a URL or a hostname you plant where no agent or decoy listener can go: a wiki page, a password manager entry, a mail folder, a config file on a host you do not manage. When someone requests the URL or resolves the hostname, the manager raises a `canary-token-triggered` finding (high) on the token's client and site.

Create, copy, disable and re-enable tokens in the **Canary tokens** section of the client's Decoys tab. Client admins and organization administrators can manage them.

**Create token** asks for:

- the kind,
- the site,
- a label of up to 80 characters saying where you will plant it,
- for a URL token, the answer: a one pixel image or Not found.

The new token's link or hostname is shown in a box to copy. The kind list has seven groups: **Links** (URL, DNS and an email address), **Documents and files** (Word, Excel and PDF documents, a QR code, a cloned-site script, a Windows folder and a sensitive command), **Infrastructure** (a kubeconfig with its own decoy Kubernetes API, a WireGuard profile, a MySQL dump), **Web apps** (a web app trap; see [Lateral Movement and Research](Lateral-Movement-and-Research)), **Cloud** and **Identity** (see [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires)) and **AI agents** (see [AI-Agent Tripwires](AI-Agent-Tripwires)). A file token's row has a **Download** button for its file; [canary tokens](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/canaries.md#file-tokens) lists what each does and the rule it raises.

The table lists each token's label, kind, site, state (`active` or `disabled`), hits and last hit, and its five newest hits. Disable and Enable act on one row at a time. A disabled token records nothing.

Write labels you are content for the site's viewers to read: the label appears on the evidence page and in the handoff packet. It is never shown to whoever triggers the token and never written to the audit log.

### URL tokens

A URL token is `<base>/c/<ident>`, served by the manager itself. Anything may follow the ident (`<base>/c/<ident>/q3-payroll.pdf`), so the link can look like a document.

The base is, in order: the canary link base (**Settings, Reachability**, or `DF_CANARY_BASE_URL`) if set, else the public address, else the address the console was opened on. Set a canary link base to give tokens a less obvious host name that reaches the same manager, and add that host name to the allowed host names. The token must be reachable from where you plant it: run the [reachability self-test](Settings-Sign-in-and-Maintenance#reachable-tokens).

| Behaviour | Detail |
|---|---|
| Methods | `GET` and `HEAD` are answered; every other method gets the same 405 |
| Answer | A 1x1 transparent GIF (`gif`, the default, for use as a web bug) or a plain 404 page (`notfound`, which looks like a dead link) |
| State | No session, no CSRF check, no cookie; every answer carries `Cache-Control: no-store` |
| Unknown tokens | An unknown, malformed, disabled or DNS ident gets exactly the answer of a `notfound` token, and a disabled `gif` token still answers the GIF. No answer tells whether a token exists or is enabled |

### DNS tokens

A DNS token is the hostname `<ident>.<zone>`, and any name ending in it (`backup.<ident>.<zone>`) triggers it too. Whoever resolves it makes their resolver ask the zone's name server, which is the `canary-dns` service.

DNS tokens need a zone delegated to `canary-dns`. Until `DF_CANARY_DNS_ZONE` is set, the console shows "DNS tokens need a delegated zone" and the DNS kind is disabled in the form. Setting up the zone and the service is a host task: see [Operations Runbook](Operations-Runbook) and [Configuration Reference](Configuration-Reference).

`canary-dns` answers every name in its zone the same way, token or not, so no reply says whether a token exists. A token created moments ago starts recording within 10 seconds.

## What a hit records

| | URL hit | DNS hit |
|---|---|---|
| Source | The socket peer of the request | The resolver that asked |
| Detail | Method; the path after the ident; the query parameter names (at most 20, each at most 64 characters); the user agent; the referer as scheme, host and path; `Accept-Language`, `X-Forwarded-For` as received and `Via` when sent. Text is cut at 256 characters | The query name (at most 253 characters), the query type and the labels left of the ident |

What a hit never records: cookies, the `Authorization` header, query parameter values, the referer's query, fragment or user name and password, and any other header. Values in a query string can carry secrets from whoever triggered the token, so only the names are kept.

**The source address.** For a URL hit it is the caller's address. Behind the bundled Caddy or Cloudflare Tunnel that needs no setting: on a Compose install both are trusted proxies already. Behind your own reverse proxy or load balancer, the hit is credited to the proxy's address unless you list it under **Settings, Reachability, Trusted proxies**; the manager then takes the right-most `X-Forwarded-For` address, the one your proxy appended. `X-Forwarded-For` as received is kept as evidence; anything left of the trusted entry came from the caller and can be forged. For a DNS hit the source is always a resolver, not the person who looked the name up, and the finding says so.

### Folding

Per token, the first hit in a 60 second window becomes an observation and a finding. Later hits in that window are folded into it: they count in the token's hits and show as "+N folded" in the console and "+N more within 60 s" on the evidence page.

On a full site a hit makes room for itself: see [Quotas](Organization-Clients-and-Sites#quotas).

### Link previews

Chat and mail services fetch links to draw a preview, which also triggers a URL token. A preview is not suppressed, because it means someone pasted the token into that service. The evidence says "link preview by <service>", and the attribution says the address is likely the service's.

Previews are recognised by user agent from a fixed table: Slack, Microsoft Teams, Microsoft Outlook or Teams, Discord, Telegram, WhatsApp, Facebook, X, LinkedIn and Mattermost. The user agent is chosen by the client, so the evidence presents the service as the likely source.

### Recording

Hits are recorded after the answer has been sent, by a background recorder, so an answer never waits on the database. The recorder holds up to 1000 waiting hits; beyond that a hit is dropped and counted, with a warning in the log at most once a minute. On a clean stop `canary-dns` spends up to 5 seconds recording waiting hits first.

### Privacy

Hit records hold IP addresses, user agents and host names of whoever triggered a token, who may be a bystander (a mail scanner, a colleague, a preview bot). They live in the manager database with the other observations, under the site's retention and quota, and are visible to anyone who can see that site's findings. The token's ident appears in exports to your destinations like any placement id.

## Where a finding goes

Every decoy and token feeds the same pipeline: an observation, a finding under a rule, an incident, and notices to your destinations. See [Incidents and Response](Incidents-and-Response).

## See also

- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
- [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires)
- [AI-Agent Tripwires](AI-Agent-Tripwires)
- [Incidents and Response](Incidents-and-Response)
- [Lateral Movement and Research](Lateral-Movement-and-Research)
- Repository docs: [canaries.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/canaries.md), [web-deception.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/web-deception.md), [agent.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md), [api.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/api.md)
