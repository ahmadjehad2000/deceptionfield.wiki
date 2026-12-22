# Settings, Sign-in and Maintenance

What an MSSP administrator sets in the console, how everyone signs in, and how the install keeps itself healthy. New in 0.2.4.

## Settings in the console

**Settings** (`/app/settings`, MSSP admins) edits everything the manager reads while it runs, without editing `manager.toml` or restarting anything. Only `secret_file` and `[postgres]` stay on the host. One tab per area: Organization, Reachability, Sign-in, Capture and research, Payload fetching, Enrichment, AI, Cloud connectors, Destinations, Threat intel, Reports, Agents, and Health and backups.

- Each field says where its value comes from: **Set in manager.toml** (locked: the file wins), **Set here**, or **Default**. **Reset** returns it to the default. A table in the file, such as `[destination_profiles]`, locks the whole section.
- AI providers, cloud connectors, destination profiles and TAXII collections are added from a form built from their type.
- Secrets typed in the console (API keys, client secrets, webhook URLs, CA certificates) are stored encrypted with a key derived from `manager.key` and never shown again. A `*_file` field in the console takes the secret itself, never a path on the host; to keep a secret in a file, name the file in `manager.toml`. A path typed into the console in 0.2.4rc1 is not read: its destination's deliveries say so. An NDJSON archive set in the console writes under `exports/`.
- **A change needs a recent second factor.** Saving or resetting a key or a section needs a console session whose code or passkey was used in the last 15 minutes. Past that, the console asks for a code or a passkey once and then saves. An API token can read the settings but never change them (403 `step_up_required`). A single sign-on session past 15 minutes is asked to sign in again.
- Every change and reset is in the audit log, never with a secret's value; a save that changes nothing is not. A change reaches every process within 10 seconds; the few that need a restart say so.

The full list of tabs and keys is in [Configuration Reference](Configuration-Reference#settings-in-the-console).

## A second factor for everyone

Every local account signs in with a password and a second factor: an authenticator app (TOTP) or a passkey (WebAuthn), plus ten single-use recovery codes shown once. There is no switch to turn this off.

- **First administrator.** The setup wizard adds an authenticator app as the account is created.
- **Everyone else** is sent to **Add a second factor** (`/login/enrol/`) at their first password sign-in. Nothing else opens until it is done; the API answers 401 `mfa_required`.
- **Later sign-ins** ask, after the password, for a code from the app, a recovery code or the passkey (`/login/verify/`).
- A passkey needs HTTPS or `localhost`, and works only at the host name it was made at.
- Ten wrong codes in a row lock the second step for 15 minutes.
- Wrong passwords are slowed too: ten for one user name from one address in 15 minutes lock that name from that address, and thirty from one address, whatever the names, lock the address, each for 15 minutes. The account itself is never locked, so nobody can keep a person out from elsewhere. Each lock is audited as `signin.lockout`.
- Single sign-on users are exempt: their identity provider asks for its own second factor.
- API and MCP tokens are unaffected.

**Your settings** (from your username in the header) are each person's own:

- **Preferences**: time zone, clock, exact or relative times, and the page that opens when you sign in. Records, reports and exports stay in UTC.
- **Security**: changes your password, which ends your other sessions; lists your factors, adds an authenticator app or a passkey, removes one (never the last) and makes new recovery codes, which it shows once.
- **API tokens**: make one with an end date, see its last use, revoke it. Making one asks for a recent second factor.
- **Devices**: where you are signed in; sign out one or all the others. *Password given, no second factor* means that somebody has your password.
- **Branding** (MSSP admins): the organization's name, colours and logo.

**Settings, Sign-in** lists everyone with access and how many factors each has. An MSSP admin can **Reset second factor** for a lost phone or key: it removes that person's factors and recovery codes and signs them out everywhere, and their next sign-in sets a new factor. An MSSP admin can also **Deactivate** an account other than their own: it is signed out, cannot sign in, and its API tokens stop working; its roles are kept for when it is turned back on with **Activate**. A locked-out administrator is reset from the host: `docker compose run --rm manager --config /config/manager.toml mfa-reset USERNAME`. Single sign-on (OIDC) is set on the same tab.

See [Signing in](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/sign-in.md).

## Reachable tokens

Canary links, DNS names and agent sync must be reachable from where an intruder or an agent is.

- `DF_PUBLIC_HOST=df.example.com` at install (`curl ... | DF_PUBLIC_HOST=df.example.com sh`) runs Caddy on ports 80 and 443 with Let's Encrypt, serving token paths, agent sync and downloads only (`DF_PUBLIC_CONSOLE=1` adds the console).
- `DF_TUNNEL=1` with a Cloudflare named-tunnel token opens no port at all. Token hits then pass through Cloudflare.
- Or put your own TLS proxy in front, and set the public address, allowed host names and secure cookies in **Settings, Reachability**.
- **Settings, Reachability, Run the self-test** checks from outside: the name resolves, the certificate is valid, a token path answers as this manager, and a public resolver reaches the DNS zone. Each failure says what to fix. The self-test never raises a finding.

A token hit is credited to the caller's address. On a Compose install the bundled Caddy and tunnel are trusted already; behind your own proxy, add its address under **Settings, Reachability, Trusted proxies**. Addresses you add there are merged with the bundled ones, and the setting shows the whole list in effect. Commands for an existing install: [Operations Runbook](Operations-Runbook#make-the-manager-reachable).

See [Reachability](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reachability.md).

## Backups, health and diagnostics

- The `backup` service writes a daily archive (the database, `manager/` and the bundled sensor's key and `sensor.toml`, so secrets too) to `DF_HOME/backups`, keeps 14 by default, and restores with `docker compose run --rm backup restore FILE`. See [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades).
- **Settings, Health and backups** shows each service's heartbeat and version, pending migrations, disk, the delivery queue, the certificate, the reachability self-test and the last backup, with what to fix first. While decoy replies are on and the `ai-worker` is not running, that is listed as a problem too. **Back up now** says when no backup service runs. It also sets how many backups to keep, the backup hour, and where health notices go.
- **Download diagnostics** gives a support bundle without secrets: versions, the health above, every setting as the console shows it (a secret only as set or not), counts, and the manager's last 200 warnings and errors. Every download is audited.

## Agents that keep up

- **Automatic updates**: an agent older than the one its manager bundles fetches the new binary, checks its SHA-256, swaps it in and restarts; it rolls back if the new one does not sync within 5 minutes or 3 starts, and that version is not offered to it again. Off for everyone in **Settings, Agents**, or paused per client in the client's **Agents** section. Agents of 0.2.3 are replaced by hand once. See [Deploying Agents and Sensors](Deploying-Agents-and-Sensors#automatic-updates).
- **Health history**: every minute the worker records each change of a sensor, decoy listener, packet capture or destination (kept 90 days), with a 7-day strip on the agent's Status tab.
- **Health notices**: a bad state that lasts 5 minutes sends a notice to the organization's chat, email and webhook destinations (or the client's too, or none: **Settings, Health and backups, Health notices go to**), and another when it recovers.
- **Reports by email**: name an organization email destination in **Settings, Reports**, list up to ten recipients under the client's **Reports, Email**, and each scheduled monthly report arrives as a PDF. See [Reports and Usage](Reports-and-Usage#email).

## Onboarding in three steps

The setup wizard has four steps: the mode is chosen with the administrator, who also sets an authenticator app. Client onboarding has three: the client, the install and ready. The install screen shows the agent connect and the first test arrive, and can be left for later. **Finish setting up** on the client's Overview lists what is left (a plan, a reporting sensor, a canary token, alerts, the reachability self-test), each linked to the page that finishes it. See [Getting Started](Getting-Started).

## The older pages are gone

The manager's server-rendered pages (the overview, fleet, deployments, trip tests, runtime settings, findings, observations, placements, site destinations) are now **Operations** in the console (`/app/ops`), with an API under `/api/v1/operations/`. Their old addresses redirect permanently to the matching console page, keeping the query string. Signing in lands on the console; someone with only site roles lands on Operations.

## See also

- [Getting Started](Getting-Started)
- [Security Model](Security-Model)
- [Operations Runbook](Operations-Runbook)
- [Configuration Reference](Configuration-Reference)
- [Troubleshooting](Troubleshooting)
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md#settings-in-the-console), [sign-in.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/sign-in.md), [reachability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reachability.md), [backups.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/backups.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md#operations)
