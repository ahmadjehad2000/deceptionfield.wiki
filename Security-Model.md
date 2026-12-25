# Security Model

This page covers how Deceptionfield protects itself and its tenants: tenant isolation, roles, sign-in, how secrets are handled, the outbound guard and approved hosts, network isolation, what decoy endpoints reveal, why honey credentials are bait, what research capture keeps, and how to report a vulnerability.

Deceptionfield is a security tool that listens on your network, so it is built to protect itself and its tenants first.

## Tenant isolation

Access is organised as Organization > Client > Site, and every object belongs to one client.

- **Not found, never forbidden.** A user who cannot see an object gets 404. A missing grant is never 403, so existence does not leak. 403 is used only when you can see the object but your role is too weak.
- Filters that name a client or site you cannot see return an empty list, not an error.
- Every MCP tool runs as the user who owns the token, through the same code as the REST API, so roles and tenant scope are the same.
- A cloud connector belongs to one client and only ever asks for, and counts, that client's active tokens. An event that names any other identifier is ignored and logged without the identifier.
- A destination profile restricted with `clients` can be used only for those clients' destinations.
- The [Sources](Investigation-and-Insights#sources) view shows a client's own people only their own client's activity; an address their client never saw is 404. Campaigns, which cross clients, are for MSSP roles only.
- Pull-only feeds never name a client.
- A portal user sees an organization-scope destination by its type only, not by the name the provider gave it.
- Archiving a client stops it completely: its sites grant nothing and its sensors are refused on the wire.

## Roles

Roles are granted at one level (organization, client or site) and the strongest role on a site wins. The full table is in [Organization, Clients and Sites](Organization-Clients-and-Sites).

- The console only hides controls; the API enforces roles.
- The portal role (`client_viewer`) can write nothing under `/api/v1` except its own API tokens.
- At least one `mssp_admin` must always remain.
- Host commands act as a system actor and are audited.
- The audit log is append-only: a PostgreSQL trigger rejects UPDATE and DELETE.

## Credentials and tokens

| Credential | How it is kept |
|---|---|
| Setup code | Shown once; only its SHA-256 digest is stored; valid 24 hours; works once; refused once an administrator exists |
| API token (`dft_...`) | Shown once; only a SHA-256 digest is stored; expires in 1 to 365 days or never; stops working when its user is deactivated or loses every grant |
| Invitation token | Shown once; only its digest is stored; works once |
| Enrolment token (`dfe_...`) | Shown once; only its SHA-256 digest is stored; single use or bounded fleet use; revocable |
| Sensor and agent credentials | Issued at enrolment; revoking replaces the credential so the next request is refused with 403 |
| Feed token | Shown once; reads the pull-only feeds and nothing else; revocable |
| Authenticator app secret | Encrypted under `secret_file`; each code is accepted once |
| Passkey | Its public key, credential id and counter; no attestation is requested |
| Recovery codes | Ten, shown once; only their SHA-256 digests are stored |

Passwords are 12 to 128 characters, and every local account also needs a second factor. Tokens for agents should travel in the environment (`DF_ENROLL_TOKEN`), not on a command line.

## Secrets handling

Secrets (API keys, webhook URLs and signing secrets, SMTP passwords, PSA credentials, cloud reader credentials, AI provider keys, CA certificates) live in files on the host, named by `*_file` fields of `manager.toml`, or, when an MSSP admin types one in **Settings**, in the database encrypted with a key derived from `manager.key`. A secret typed in the console is never shown again.

- They are read at the moment of use: at send time, at each poll, for each call.
- They are never stored in the database in clear, returned by the API, shown again in the console, written to the audit log or logged.
- The API and the console show a profile by name only.
- A destination's options can never set an endpoint, a secret or a file path; a save that tries is refused. A destination *profile* saved on **Settings** takes the secret itself in its `*_file` fields, never a path on the host, and an NDJSON archive set there writes only under `exports/`. Paths stored by 0.2.4rc1 are refused, not read.
- A delivery's reason, a test's result and a connector's reason come from fixed lists of sentences, never from what the remote end said.
- The files belong to the container user (uid 10001), mode 0600, in directories of mode 0700.

The one deliberate exception is a honey credential's bait secret; see below.

## The outbound guard and approved hosts

Two controls decide where the install may send.

**Approved hosts.** A destination can only use a profile, and only MSSP admins (on **Settings**) or the host administrator (in `manager.toml`) define profiles. AI providers and cloud connectors are defined the same way. Everyone else picks a profile by name and cannot type an address. So the set of outbound endpoints is exactly what those two approve. Keep the number of MSSP admin accounts small.

**The SSRF guard.** Before every send the worker resolves the destination's host and checks each address:

| Address | Result |
|---|---|
| Link-local (including the cloud metadata address `169.254.169.254`), `fd00:ec2::254`, `100.100.100.200`, unspecified, multicast, reserved, and anything else not globally routable | Always refused |
| Loopback, RFC 1918, CGNAT, IPv6 unique-local | Refused unless the profile sets `allow_private = true` |
| `http://` URLs | Refused unless the profile sets `allow_http = true` |

- A refused send is `rejected` with `Destination address refused`.
- HTTP requests ignore proxy environment variables, follow no redirects (a 3xx answer is a rejection) and time out after 10 seconds.
- The same rules apply to AI providers and cloud connectors.
- Profiles come only from MSSP admins and the host's administrator.

## Network isolation

- The `database`, `wire`, `emulation`, `public`, `fetch` and `ai` networks are internal, with no route out.
- The manager, the database, the backup service and the sensor have no route to the internet. On Compose the manager gets decoy replies from a self-hosted model through the `ai-worker`, on the internal `ai` network that only those two join. The relay's key is derived from the manager's secret key, and neither side logs what an intruder typed.
- Only the workers (`worker`, `enrich-worker`, `intel-worker`, `ai-worker`, `cloud-worker`), the Tor client and the Cloudflare tunnel join `egress`, which gives them a route out and publishes nothing. The fetch worker's only way out is Tor, so an intruder's server never sees your address.
- Once a day the `worker` asks `api.github.com` for this project's releases. The request names no version and nothing about the install; GitHub sees the address. `updates.url` asks a copy of your own instead, and `updates.check` turns it off. The client portal never shows the version.
- The ingress publishes on `127.0.0.1` only. Exposing the manager is a deliberate step: Caddy (`DF_PUBLIC_HOST`, ports 80 and 443, serving only token paths, agent sync and agent downloads unless `DF_PUBLIC_CONSOLE=1`), a Cloudflare Tunnel, or your own TLS reverse proxy, with secure cookies and the allowed host names set.
- `canary-dns`, `canary-smtp`, `enrich-worker`, `fetch-worker`, `tor` and `cowrie` run with a read-only file system, no capabilities and `no-new-privileges`. The manager and sensor containers run as an unprivileged user.
- The SSH decoy runs in its own isolated network; only the sensor reaches it.

See [System Architecture](System-Architecture).

## The console and the API surface

- The console shell is served with a Content-Security-Policy that allows only its own origin (`default-src 'self'`, inline styles, `data:` images, no framing).
- Session requests with unsafe methods must carry the CSRF token.
- `/mcp` accepts a bearer token only, refuses a browser `Origin` that is not the manager's own, limits each token to 60 requests a minute and refuses bodies over 64 KiB.
- Text an attacker chose is returned to MCP clients under a key named `untrusted`, and every tool tells the model to treat it as data. Keep a person in the loop for the acting tools.
- Branding accepts only strict `#rrggbb` colours and a real PNG logo.
- The usage CSV prefixes cells that a spreadsheet would run as a formula.

## What decoy endpoints reveal

Nothing about tokens that are not there.

- **Canary URLs.** An unknown, malformed, disabled or DNS ident gets exactly the answer of a `notfound` token, and a disabled `gif` token still answers the GIF. No answer tells whether a token exists or is enabled.
- **Canary DNS.** `canary-dns` answers every name in its zone the same way, token or not, with no recursion and no outbound traffic. No reply waits on the database.
- **AI-agent lures.** An ident that is not an active token of the route's kind gets the same 404, headers and body as an unknown URL token, whatever the method, path or body.
- **The AD ingest route.** A missing or wrong signature, a stale timestamp, an oversized body or an unknown ident all get the same 404. The route does not say which.
- **Enrolment.** An unknown, used, exhausted, revoked, expired or archived-client token gets one uniform 403.

An ident is not a secret: whoever has it can trigger the token, which is the point.

What a hit keeps is limited on purpose: never cookies, never the `Authorization` header, never query parameter values, never a request body. A key presented to a honey LLM endpoint is compared in constant time and reduced to one word.

## Honey credentials are bait

A token stores a honey credential's secret and shows it to client admins, because it is the thing you plant. It is labelled as bait wherever it is shown, and it is never in the audit log.

**It must open nothing.** Create every honey principal powerless: an AWS user with no policy and no group, an Azure application granted nothing, a GCP service account with no role, a directory user with no licence, roles or group memberships. [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires) says how for each. Never give a token a credential that can do anything.

The connector's reader credentials are real and are handled as secrets: files only, least privilege (`cloudtrail:LookupEvents`; `AuditLog.Read.All`; `roles/logging.privateLogViewer`), read-only. The manager never creates, changes or disables anything at a provider.

## AI and hostile evidence

When AI summaries are on:

- Only the `ai-worker` calls a provider for summaries and report narratives. Decoy replies use a self-hosted provider only, never a hosted one, so what an intruder typed never leaves for a provider someone else runs.
- For a hosted provider, client data is replaced by placeholders and free-text evidence is left out.
- Evidence is sent as data, the model is given no tools, and the answer must match a closed schema or it is discarded.

See [AI Summaries](AI-Summaries).

## On endpoints

The network decoys run in a process of their own that has no user, no capability and no file of the host; the agent opens their ports and passes on what they saw. On a Linux host whose service is from before 0.2.5-hotfix, run `sudo deceptionfield-agent service install` once: until then the decoys run with the agent's rights ([docs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md#the-decoys-own-process)).

- The agent's state directory is mode 0700 (Linux, macOS) or has a protected ACL for `SYSTEM` and `BUILTIN\Administrators` only (Windows). On Windows it refuses a directory with a foreign owner or a reparse point.
- The agent never overwrites a file it did not place, and writes decoy files through a no-follow handle.
- The agent never logs the token, the credential or request bytes.
- Install commands check the binary against a pinned SHA-256 before installing it.
- The cached plan (`desired.json`) tells anyone who can read it which ports and paths are decoys, which is why the directory is protected.

## A manager in the wrong hands

From 0.2.5-hotfix, an agent limits its manager, whoever runs it:

- **It installs only a later release, signed with a key that no manager and no workflow has.** An agent of 0.2.5 or earlier compared a checksum that came from the manager.
- **It writes no file that can run a program**, never over somebody's file, and only in the two folders set on the machine. In users' SSH settings, shell histories and saved sessions it writes only the lines breadcrumbs consist of.
- **A new version goes to a few agents first**, one of each system. The others follow a day later, unless one of the first puts it back (**Settings, Agents**).

What remains: whoever has the manager can change or remove decoys, open more ports for decoys, capture packets around decoy hits and read what decoys caught. [If the manager is taken over](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/compromise.md) is the plan for that day.

## One account, one backup

- **A second admin approves** (**Settings, Approvals**, off by default): showing captured passwords, changing where updates come from, updating every agent at once, single sign-on, and getting into another admin's account ([docs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/approvals.md)).
- **Encrypted backups**: give the manager a certificate, and only its private key, which stays with you, opens a backup ([docs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/backups.md#encrypt-them)).
- **The console only from your own addresses**, and a process without a console for what comes from the internet ([docs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reachability.md#only-your-own-addresses)).
- **The audit log leaves the host** as log lines, for a SIEM the manager cannot change ([docs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md#the-audit-log-in-your-siem)).

## Sign-in

Every local account needs a second factor (an authenticator app or a passkey) before it opens anything; there is no switch to turn this off. A password-only session reaches only the sign-in pages, and the API answers it 401 `mfa_required`. Ten wrong codes lock the second step for 15 minutes. Wrong passwords are throttled: ten for one user name from one address in 15 minutes lock that name from that address, and thirty from one address lock the address, each for 15 minutes, audited as `signin.lockout`. The account itself is never locked, so nobody can keep a person out from elsewhere. Install settings change only from a console session whose second factor was used in the last 15 minutes; an API token can read them but never change them (403 `step_up_required`). Single sign-on users rely on their identity provider. API and MCP tokens are separate credentials, and creating one needs a full sign-in. See [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance).

## What research capture keeps

Research capture, on by default, keeps personal data an intruder sends: user names, passwords (encrypted under a key derived from `manager.key`), commands and sessions, for 30 days by default. Challenge-responses (NTLM, MySQL, VNC) are never stored: they are tested against planted passwords at ingest and kept only as an HMAC. Only an MSSP admin can reveal a password, download a payload or a packet capture, and each is audited. Switch to Standard per deployment or for the organization. See [Lateral Movement and Research](Lateral-Movement-and-Research#research-capture).

## Supply chain and assurance

CI runs govulncheck on the agent binaries, gosec, pip-audit, npm audit and Trivy, and fuzzes every decoy parser; a release with a fixable critical vulnerability in its image is held back, and OpenSSF Scorecard runs weekly. Releases are signed with cosign and carry an SBOM. There has been **no third-party audit**. The [threat model](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/threat-model.md) lists the assets, the attackers, the trust boundaries and what is left to you.

## Reporting a vulnerability

Report privately through GitHub Security Advisories: open the repository's Security tab and choose "Report a vulnerability". Do not open a public issue for a vulnerability.

Include the version, what you found, steps to reproduce, and the impact you see. The maintainers acknowledge the report, work with you on a fix, and credit you when it ships unless you prefer not to be named.

| Version | Supported |
|---|---|
| Latest 0.2.x release | Yes |
| Earlier releases | No. Upgrade to the latest 0.2.x release; see [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades) |

Releases are signed with keyless cosign by the repository's release workflow: the image, the checksum lists and the installer. The installer checks the image when cosign is installed.

## See also

- [System Architecture](System-Architecture)
- [Organization, Clients and Sites](Organization-Clients-and-Sites)
- [Configuration Reference](Configuration-Reference)
- Repository: [SECURITY.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/SECURITY.md), [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [notifications.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md)
