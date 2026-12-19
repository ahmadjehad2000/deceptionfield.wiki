# Security Model

This page covers how deceptionfield protects itself and its tenants: tenant isolation, roles, how secrets are handled, the outbound guard and approved hosts, network isolation, what decoy endpoints reveal, why honey credentials are bait, the release signature tooling, and how to report a vulnerability.

deceptionfield is a security tool that listens on your network, so its own posture matters.

## Tenant isolation

Access is organised as Organization > Client > Site, and every object belongs to one client.

- **Not found, never forbidden.** A user who cannot see an object gets 404. A missing grant is never 403, so existence does not leak. 403 is used only when you can see the object but your role is too weak.
- Filters that name a client or site you cannot see return an empty list, not an error.
- Every MCP tool runs as the user who owns the token, through the same code as the REST API, so roles and tenant scope are the same.
- A cloud connector belongs to one client and only ever asks for, and counts, that client's active tokens. An event that names any other identifier is ignored and logged without the identifier.
- A destination profile restricted with `clients` can be used only for those clients' destinations.
- A portal user sees an organization-scope destination by its type only, not by the name the provider gave it.
- Archiving a client stops it completely: its sites grant nothing and its sensors are refused on the wire.

The project's test suite checks isolation route by route.

Known leaks of existence, all documented:

- Site names and sensor names are unique across the whole install, so an administrator of one client can tell that a name is taken. Prefix names with the client slug.
- Accepting an invitation with a taken username says so.
- `[destinations]` in the configuration file are install-wide and receive every client's observation records.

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

Passwords are 12 to 128 characters. Tokens for agents should travel in the environment (`DF_ENROLL_TOKEN`), not on a command line.

## Secrets handling

Secrets (API keys, webhook URLs and signing secrets, SMTP passwords, PSA credentials, cloud reader credentials, AI provider keys) live in files on the host, named by `*_file` fields of `manager.toml`.

- They are read at the moment of use: at send time, at each poll, for each call.
- They are never stored in the database, returned by the API, shown in the console, written to the audit log or logged.
- The API and the console show a profile by name only.
- Console options can never set an endpoint, a secret or a file path; a save that tries is refused.
- A delivery's reason, a test's result and a connector's reason come from fixed lists of sentences, never from what the remote end said.
- The files belong to the container user (uid 10001), mode 0600, in directories of mode 0700.

The one deliberate exception is a honey credential's bait secret; see below.

## The outbound guard and approved hosts

Two controls decide where the install may send.

**Approved hosts.** People in the console cannot type an address. A destination can only use a profile that the host administrator wrote in `manager.toml`. AI providers and cloud connectors are defined the same way. So the set of outbound endpoints is exactly what the host configuration approves.

**The SSRF guard.** Before every send the worker resolves the destination's host and checks each address:

| Address | Result |
|---|---|
| Link-local (including the cloud metadata address `169.254.169.254`), `fd00:ec2::254`, `100.100.100.200`, unspecified, multicast, reserved, and anything else not globally routable | Always refused |
| Loopback, RFC 1918, CGNAT, IPv6 unique-local | Refused unless the profile sets `allow_private = true` |
| `http://` URLs | Refused unless the profile sets `allow_http = true` |

- A refused send is `rejected` with `Destination address refused`.
- HTTP requests ignore proxy environment variables, follow no redirects (a 3xx answer is a rejection) and time out after 10 seconds.
- The same rules apply to AI providers and cloud connectors.
- `elastic` and `ndjson` destinations are not checked.
- The name is resolved once for the check and again by the request, so a name that changes its answer between the two is not caught. Profiles come only from the host's administrator.

## Network isolation

- The `database`, `wire` and `emulation` networks are internal, with no route out.
- The manager, the database and the sensor have no route to the internet.
- Only the workers (`worker`, `intel-worker`, `ai-worker`, `cloud-worker`) join `egress`, which gives them a route out and publishes nothing.
- The ingress publishes on `127.0.0.1` only. Exposing the manager is a deliberate step: your own TLS reverse proxy, `secure_cookies = true` and `hosts`.
- `canary-dns` and `cowrie` run with a read-only file system, no capabilities and `no-new-privileges`. The manager and sensor containers run as an unprivileged user.
- The SSH decoy runs in its own isolated network; only the sensor reaches it.

See [System Architecture](System-Architecture).

## The console and the API surface

- The console shell is served with a Content-Security-Policy that allows only its own origin (`default-src 'self'`, inline styles, `data:` images, no framing).
- Session requests with unsafe methods must carry the CSRF token.
- `/mcp` accepts a bearer token only, refuses a browser `Origin` that is not the manager's own, limits each token to 60 requests a minute and refuses bodies over 64 KiB.
- Text an attacker chose is returned to MCP clients under a key named `untrusted`. That is a mitigation, not a guarantee: keep a person in the loop for the acting tools.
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

- Only the `ai-worker` calls a provider.
- For a hosted provider, client data is replaced by placeholders and free-text evidence is left out.
- Evidence is sent as data, the model is given no tools, and the answer must match a closed schema or it is discarded.

See [AI Summaries](AI-Summaries).

## On endpoints

- The agent's state directory is mode 0700 (Linux, macOS) or has a protected ACL for `SYSTEM` and `BUILTIN\Administrators` only (Windows). On Windows it refuses a directory with a foreign owner or a reparse point.
- The agent never overwrites a file it did not place, and writes decoy files through a no-follow handle.
- The agent never logs the token, the credential or request bytes.
- Install commands check the binary against a pinned SHA-256 before installing it.
- The cached plan (`desired.json`) tells anyone who can read it which ports and paths are decoys, which is why the directory is protected.
- Agent binaries are not code-signed yet.

## Release signature tooling

No release has been published yet. The tooling is in place for when one is:

- Each release carries a wheel, a source archive, `sbom.cdx.json`, `SHA256SUMS` and `SHA256SUMS.sig`, an Ed25519 signature over the checksums. Agent binaries have their own `agent-SHA256SUMS` and `agent-SHA256SUMS.sig`.
- Verify with the public key `keys/release.pub` **from the git repository**, not only the copy attached to a release. A key attached to the release proves nothing if the release itself was tampered with.

  ```sh
  deceptionfield-verify-update DIR --trusted-key keys/release.pub --version X
  ```

  The command checks the signature, then every file against `SHA256SUMS`, without installing anything.
- The container image is to be signed with keyless cosign by the release workflow.
- `install.sh` is not covered by `SHA256SUMS`. Read it before you run it; it is short.

Until a release exists, you build the image from a checkout you can inspect.

## Reporting a vulnerability

Report privately through GitHub Security Advisories: open the repository's Security tab and choose "Report a vulnerability". Do not open a public issue for a vulnerability.

Include the version, what you found, steps to reproduce, and the impact you see. The maintainers acknowledge the report, work with you on a fix, and credit you when it ships unless you prefer not to be named.

| Version | Supported |
|---|---|
| Latest 2.x pre-release | Yes |
| 1.x | No |

## See also

- [System Architecture](System-Architecture)
- [Organization, Clients and Sites](Organization-Clients-and-Sites)
- [Configuration Reference](Configuration-Reference)
- [Known Limits](Known-Limits)
- Repository: [SECURITY.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/SECURITY.md), [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [notifications.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md)
