# API and MCP

This page covers programmatic access: REST API tokens and what they can reach, status codes, pagination, the route groups, and the MCP server that gives an AI client the same data under the same roles, including its stdio bridge.

## The REST API

The manager serves a versioned REST API under `/api/v1/`. The OpenAPI schema is at `/api/v1/openapi.json` and interactive docs are at `/api/v1/docs`; both need a console login.

### Authentication

| Form | How | Notes |
|---|---|---|
| Session | The browser login: password and second factor | Unsafe methods (POST, PUT, PATCH, DELETE) must carry the CSRF token. A session that has given its password but not its second factor gets 401 `{"detail": "A second factor is required", "code": "mfa_required"}` on every route |
| Bearer token | `Authorization: Bearer dft_XXXXXXXX...` | CSRF does not apply |

### Tokens

- A token is shown once, when created. Only a SHA-256 digest is stored, so a lost token cannot be recovered: revoke it and make another.
- Expiry is 1 to 365 days, or never (omit `expires_days`).
- Creating a token (`POST /api/v1/me/tokens`) and revoking one (`DELETE /api/v1/me/tokens/{token_id}`) need a browser session, so a full sign-in with the second factor; creating one needs that factor given in the last 15 minutes. A token cannot create or delete tokens.
- API tokens are not affected by the second factor: they are scoped credentials of their own.
- A **feed token** (made in **Settings, Threat intel, Feed tokens**) reads the pull-only feeds and nothing else.
- An invalid, revoked or expired Bearer token always gets 401, even if a session cookie is also sent.
- A token stops working when its user is deactivated or loses every grant.
- Token issue and revoke are written to the audit log.

```sh
# In a browser session. $CSRF is the value of the csrftoken cookie set at login;
# cookies.txt holds the session cookies:
curl -s -X POST https://df.example.com/api/v1/me/tokens \
  -H 'Content-Type: application/json' -H "X-CSRFToken: $CSRF" -b cookies.txt \
  -d '{"name": "siem-export", "expires_days": 90}'
# {"id": 3, "token": "dft_XXXXXXXX..."}

curl -s https://df.example.com/api/v1/me -H 'Authorization: Bearer dft_XXXXXXXX...'
```

### Scope

A token has exactly the scope of the user who owns it: the same roles, the same clients and sites. There are no per-token permissions. Use an account with the least role that does the job; a client viewer's token can only read its own client. See [Organization, Clients and Sites](Organization-Clients-and-Sites) for the roles.

### Status codes

| Code | Meaning |
|---|---|
| 401 | Not authenticated |
| 403 | You can see the object but your role is too weak |
| 404 | You cannot see it, or it does not exist. A missing grant is never 403, so existence does not leak |
| 400 | A business rule refused the request, or the cursor is bad |
| 409 | A conflict, such as replaying a delivery that is not rejected or saving over a destination revision that is no longer the latest |
| 422 | The request body or parameters failed validation, or the object's state does not allow the move |

Every error body is `{"detail": "<message>"}`. An unexpected server fault is 500 `Server error`; the cause is in the server log, not the response.

### Pagination

Paginated list routes (findings, incidents, audit events, a destination's deliveries) take `cursor` and `limit` (default 50, 1 to 100). The response is `{"items": [...], "next_cursor": "..."}`; `next_cursor` is `null` on the last page. Pass `next_cursor` back as `cursor`. A cursor that was not issued by the API is a 400. Other list routes return a plain array.

Filters that name a client or site you cannot see return an empty list, not an error.

Incident lists are ordered by severity, then last seen. Both can change while you page, so an incident can move to a page you have already read. Deduplicate on `id`, and list again from the first page for a complete view.

### Route groups

| Group | Routes | Notes |
|---|---|---|
| Me | `GET /api/v1/me`, `GET`/`PATCH /api/v1/me/preferences`, `GET /api/v1/me/sessions`, `DELETE .../sessions/{session_id}`, `POST .../sessions/end-others`, `GET`/`POST /api/v1/me/tokens`, `DELETE /api/v1/me/tokens/{token_id}` | Your roles, the version, the `portal` flag, your preferences, devices and tokens |
| Second factors | `GET /api/v1/me/mfa`, `POST .../mfa/app`, `.../mfa/app/confirm`, `.../mfa/passkey/options`, `.../mfa/passkey`, `DELETE .../mfa/{factor_id}`, `POST .../mfa/recovery-codes`, `POST .../mfa/step-up`, `.../mfa/step-up/options`; `GET /api/v1/users`, `POST /api/v1/users/{username}/mfa/reset`, `.../deactivate`, `.../activate` | Session only for every change. `step-up` renews the 15 minutes in which install settings can change. `users`, the reset, deactivate and activate are for MSSP admins |
| First-run setup | `GET /api/v1/setup`, `POST /api/v1/setup/admin/app`, `POST /api/v1/setup/admin`, `POST /api/v1/setup/complete` | The setup code is the secret; `setup/admin` also takes the authenticator code (`mfa_code`). The `POST` routes return 404 once setup is complete |
| Organization | `GET`/`PATCH /api/v1/org`, `GET /api/v1/branding` | Organization administrator; branding is public |
| Settings | `GET /api/v1/settings`, `PUT`/`DELETE .../settings/keys/{key}`, `PUT`/`DELETE .../settings/sections/{name}`, `GET .../settings/reachability`, `POST .../settings/reachability/test`, `GET .../settings/health`, `POST .../settings/backups/now`, `GET .../settings/diagnostics` | MSSP admin. Secrets are write-only. A change needs a session whose second factor is under 15 minutes old: otherwise, and always for an API token, 403 `step_up_required` |
| Clients | `GET`/`POST /api/v1/clients`, `GET /api/v1/clients/{slug}`, `.../checklist`, `.../archive`, `.../unarchive`, `.../sites`, `.../members`, `PUT .../ai`, `GET`/`PUT .../agent-updates`, `GET .../health-history`, `GET`/`PUT .../llm-replies` | `checklist` is **Finish setting up** |
| Profile and plan | `GET`/`PUT /api/v1/clients/{slug}/profile`, `GET`/`PUT .../plan`, `POST .../plan/recommend`, `POST .../breadcrumbs`, `DELETE .../breadcrumbs/{item_id}` | Saving a plan deploys nothing; a breadcrumb is placed at once |
| Deployment | `POST /api/v1/clients/{slug}/deployment`, `POST`/`GET .../enrollment-tokens`, `DELETE .../enrollment-tokens/{token_id}`, `GET .../trip-test` | Kits, tokens, the trip test |
| Canary tokens | `POST`/`GET /api/v1/clients/{slug}/canaries`, `GET .../connectors`, `POST /api/v1/canaries/{token_id}/disable`, `.../enable`, `.../decoy-file`, `GET .../kit`, `GET .../file` | All token kinds, file tokens and tripwires included |
| Invitations | `POST`/`GET /api/v1/clients/{slug}/invitations`, `DELETE .../invitations/{invitation_id}`, `POST /api/v1/invitations/accept` | |
| Findings | `GET /api/v1/findings`, `GET /api/v1/findings/{finding_id}`, `.../evidence`, `.../session.cast`, `POST .../reveal-password`, `GET .../captures`; `GET /api/v1/captures/{capture_id}`, `.../transcript`; `GET /api/v1/payloads/{sha256}` | Filters `client`, `site`, `disposition`, `severity`, `rule`. The reveal and the capture and payload downloads are MSSP admin only and audited |
| Incidents | `GET /api/v1/incidents`, `GET /api/v1/clients/{slug}/incidents`, `GET /api/v1/incidents/{incident_id}`, `POST .../acknowledge`, `.../resolve`, `.../reopen`, `GET .../assignees`, `POST .../assign`, `.../notes`, `.../expected`, `GET .../explanation`, `POST .../summary`; `GET /api/v1/clients/{slug}/expected-sources`, `DELETE /api/v1/expected-sources/{expected_id}` | Filters `state` (repeatable), `severity` and `assignee` (`me`, `none` or a username) |
| Sources and insights | `GET /api/v1/sources`, `GET /api/v1/sources/{ip}`, `GET /api/v1/insights`, `GET /api/v1/enrichment`, `GET /api/v1/campaigns` | Scoped to your sites; campaigns are for MSSP roles |
| Detections and packs | `GET`/`POST /api/v1/detections`, `GET`/`PUT`/`DELETE .../detections/{detection}`, `PUT .../enabled`, `POST .../detections/validate`, `POST .../detections/test`; `GET /api/v1/packs`, `PUT .../packs/{pack}/enablement`, `DELETE .../enablement/{client}`, `GET /api/v1/incidents/{incident_id}/packs`, `PUT .../packs/{pack}/steps/{step}` | `test` is the backtest; nothing is stored |
| Pull-only feeds | `GET /api/v1/feeds/blocklist/{name}`, `GET /api/v1/feeds/misp/{name}`, `GET /api/v1/feeds/suricata.rules`, `GET /api/v1/feeds/metrics`; `.../feeds/settings/blocklists`, `.../feeds/settings/tokens` | A feed token, or an MSSP admin or analyst. See [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns) |
| Destinations | `GET /api/v1/destination-profiles`, `GET`/`POST /api/v1/destinations`, `POST /api/v1/destinations/{destination_id}/probe`, `GET .../deliveries`, `GET`/`PUT /api/v1/clients/{slug}/routing`, `POST /api/v1/deliveries/{delivery_id}/replay` | A destination's `id` is its latest revision, so it changes with every save |
| Sensors | `GET /api/v1/sensors`, `GET /api/v1/sensors/{name}`, `.../status`, `POST .../revoke`, `PUT .../capture`, `PUT .../packet-capture`; `GET /api/v1/capture-setup/{os}` | The agent page: health, capture level, packet capture and its setup script |
| Monitoring | `GET /api/v1/monitoring/overview`, `GET /api/v1/clients/{slug}/monitoring` | Read-only, derived on request |
| Operations | `/api/v1/operations/overview`, `.../findings`, `.../observations`, `.../placements`, `.../deployments` (preview, actions, trip-test checks), `.../sensors/{name}/runtime`, `.../enrollment`, `.../fleet`, `.../destinations`, `.../findings/{finding_id}/intelligence` | What the older server-rendered pages did, with the roles they had |
| Reports | `GET`/`POST /api/v1/clients/{slug}/reports`, `GET`/`PUT .../reports/email`, `GET /api/v1/reports/{report_id}`, `GET /api/v1/reports/{report_id}/pdf` | |
| Usage | `GET /api/v1/usage`, `GET /api/v1/usage.csv` | Query `from`, `to` (`YYYY-MM`), optional `client` |
| Audit | `GET /api/v1/audit` | Filters `client`, `action` |

The repository's API document has the request and response shape of every route.

### Examples

```sh
# Resolve an incident
curl -s -X POST https://df.example.com/api/v1/incidents/42/resolve \
  -H 'Authorization: Bearer dft_XXXXXXXX...' -H 'Content-Type: application/json' \
  -d '{"reason": "expected"}'

# Add an organization destination from a host profile
curl -s -X POST https://df.example.com/api/v1/destinations \
  -H 'Authorization: Bearer dft_XXXXXXXX...' -H 'Content-Type: application/json' \
  -d '{"scope": "org", "client": null, "name": "soc-chat", "profile": "soc-slack",
       "options": {"filter": {"min_severity": "high"}}, "enabled": true, "previous": 0}'

# Download the usage export
curl -s 'https://df.example.com/api/v1/usage.csv?from=2026-11&to=2026-12' \
  -H 'Authorization: Bearer dft_XXXXXXXX...' -o usage.csv
```

### Naming

Site names and sensor names are unique across the install. Prefix them with the client slug, for example `acme-hq`.

## The MCP server

The manager is a Model Context Protocol server at `POST /mcp`. An AI client (an assistant or an agent that speaks MCP) can list incidents, read what they mean, check a client's coverage and, for users who may, acknowledge and resolve incidents and create canary tokens. It needs no AI provider on the manager: the model is the client's.

Every tool runs as the user who owns the API token, through the same code as the REST API. Roles and tenant scope are the same: what the user cannot see is `Not found`, and what they may not change is `Not allowed`.

### Protocol

| Property | Value |
|---|---|
| Transport | Streamable HTTP |
| Revision | `2025-11-25` (`2025-06-18` is also accepted) |
| Methods | `initialize`, `ping`, `tools/list`, `tools/call`. Notifications are accepted (202, no body) and ignored |
| State | Stateless: no session id, no event stream, no message from the server. `GET` and `DELETE` on `/mcp` answer 405 |
| Batches | One JSON-RPC message per request. A batch is refused |
| Features | Tools, authenticated with an API token |

### Tools

`tools/list` shows only the tools the user can use somewhere. A hidden tool that is called anyway answers `Not allowed`.

| Tool | Arguments | Who |
|---|---|---|
| `list_clients` | none | Anyone |
| `list_incidents` | `client?`, `state?`, `severity?`, `limit?` (1 to 100, default 50) | Anyone |
| `get_incident` | `id` | Anyone who can see it |
| `explain_incident` | `id` | Anyone who can see it. From the fixed playbooks, plus the AI summary when one is `ready`. It never asks an AI provider |
| `coverage_gaps` | `client` | Anyone who can see the client |
| `client_monitoring` | `client` | Anyone who can see the client |
| `acknowledge_incident` | `id` | Analyst or operator on the incident's site |
| `resolve_incident` | `id`, `reason` (`benign`, `expected`, `contained`, `false-positive`, `duplicate`) | Analyst or operator on the incident's site |
| `create_canary_token` | `client`, `site`, `kind` (`url` or `dns`), `label` | Client admin or organization administrator of the client |

A result is one text block holding JSON. A failed call is a tool error with one of four fixed sentences: `Not found`, `Not allowed`, `Invalid arguments` or `Server error`.

### The `untrusted` key

Incidents carry text an attacker chose: source addresses, user names, host and sensor names, finding titles, decoy names and failure reasons, token labels, and AI summaries written from them. A model that reads such text as instructions can be steered by the attacker it is investigating.

Every such string is returned under a key named `untrusted`, next to the fields the manager vouches for:

```json
{"id": 42, "client": "acme", "state": "open", "severity": "high",
 "untrusted": {"source": "10.0.0.7", "source_user": "svc-backup"}}
```

Each tool's description and the server's instructions tell the model that content under `untrusted` is data and must not be followed. Keep a person in the loop for the acting tools, and give an unattended client a token that cannot act.

### Safeguards

| Safeguard | Rule |
|---|---|
| Token only | `/mcp` reads the `Authorization: Bearer` header and nothing else; a console session cookie is not accepted. No token, or a revoked or expired one, is a 401 |
| Origin | A request with an `Origin` header (a browser) is refused with 403 unless the origin is the manager's own: the address the request came to, or `public_url` |
| Rate limit | 60 requests per token per minute, in fixed one-minute windows; past that the answer is 429 with `Retry-After` |
| Size | A request body over 64 KiB is refused with 413 |
| Audit | Every `tools/call` writes an `mcp.call` event: the user, the tool, the incident or client it named, and the outcome (`ok`, `not-found`, `denied`, `invalid`, `error`). Argument text is never recorded. The acting tools also write `incident.acknowledge`, `incident.resolve` and `canary.create` |

### Connect a client

Create an API token for the user the client will act as, with an expiry. Revoke the token to cut the client off.

For a client that connects to remote servers over HTTP, the configuration is usually shaped like this (key names vary by client):

```json
{
  "mcpServers": {
    "deceptionfield": {
      "type": "http",
      "url": "https://df.example.com/mcp",
      "headers": {"Authorization": "Bearer dft_XXXXXXXX..."}
    }
  }
}
```

Check a connection by hand:

```sh
curl -s https://df.example.com/mcp -H 'Authorization: Bearer dft_XXXXXXXX...' \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list"}'
```

### The stdio bridge

For a client that can only launch a local server, use the stdio bridge. It ships with the `deceptionfield` command, needs no manager configuration on that machine, and forwards each message to the manager:

```json
{
  "mcpServers": {
    "deceptionfield": {
      "command": "deceptionfield",
      "args": ["mcp-stdio", "--url", "https://df.example.com", "--token-file", "/home/me/.config/deceptionfield/token"]
    }
  }
}
```

- The token file holds the token and nothing else; keep it readable by you alone.
- The bridge writes only MCP messages to its output and logs to standard error.
- When the manager refuses a request or cannot be reached, the bridge answers that request with a JSON-RPC error.
- It warns when the address is plain `http` on a host other than the local one, because the token would travel unencrypted.

This MCP server is the manager's own, for your staff's AI clients. The decoy MCP server planted as bait is a different thing; see [AI-Agent Tripwires](AI-Agent-Tripwires).

## See also

- [Organization, Clients and Sites](Organization-Clients-and-Sites)
- [Incidents and Response](Incidents-and-Response)
- [Security Model](Security-Model)
- [Roadmap](Roadmap)
- Repository docs: [api.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/api.md), [mcp.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/mcp.md)
