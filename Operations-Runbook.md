# Operations Runbook

This page covers the routine host tasks: starting and stopping the stack, enabling the optional services, reading logs, issuing a new setup code, resetting a second factor, editing configuration, rotating secrets, adding a destination profile or cloud connector, making the manager reachable, and checking health. Since 0.2.4 most settings are on **Settings** in the console and need no host access; this page says where.

## Conventions

The examples assume:

```sh
DF_HOME=$HOME/deceptionfield
IMAGE=$(. "$DF_HOME/.env" && echo "$DF_IMAGE:$DF_VERSION")   # the image this install runs
```

Compose commands either run from inside `$DF_HOME` or name it with `--project-directory "$DF_HOME"`. Compose reads `$DF_HOME/.env` either way.

## Start, stop, restart

| Task | Command |
|---|---|
| Start everything that is enabled by default | `docker compose --project-directory "$DF_HOME" up -d` |
| Stop the stack, keep data | `docker compose --project-directory "$DF_HOME" stop` |
| Restart the services that read `manager.toml` (after editing the file; console settings need no restart) | `docker compose --project-directory "$DF_HOME" restart manager worker` |
| Restart the sensor after a sensor change | `docker compose --project-directory "$DF_HOME" restart sensor` |
| See what is running | `docker compose --project-directory "$DF_HOME" ps` |
| Apply a change to `.env` | `docker compose --project-directory "$DF_HOME" up -d` |

The default services (`postgres`, `manager`, `worker`, `sensor`, `ingress`, `enrich-worker`, `backup`) restart unless stopped, so they come back after a host reboot once Docker starts. So do the services of the profiles in `COMPOSE_PROFILES`.

A clean stop matters for `canary-dns`: on `docker compose stop` it spends up to 5 seconds recording queued hits first.

## Optional services

Optional services are Compose profiles. The installer writes the ones it set up to `COMPOSE_PROFILES` in `.env` (`fetch` by default; `ssh`, `public` or `tunnel` when asked), and `docker compose up -d` starts those. To keep another one running, add its profile there too, separated by a comma.

| Profile | Services | Start it | Before you start it |
|---|---|---|---|
| `fetch` | `fetch-worker`, `tor` | `docker compose --project-directory "$DF_HOME" --profile fetch up -d` | Turn on **Settings, Payload fetching, Fetch payloads** (or `[fetch] enabled = true`). On an upgraded host, create `samples/` for uid 10001 first |
| `ssh` | `cowrie` | `docker compose --project-directory "$DF_HOME" --profile ssh up -d cowrie` | Set `cowrie_host = "cowrie"`, `cowrie_port = 2222` and `cowrie_log` in `sensor/sensor.toml` and restart the sensor. Run `sh cowrie-persona.sh cowrie.env` in `$DF_HOME` once, so Cowrie does not answer with its stock names |
| `public` | `caddy` | See [Make the manager reachable](#make-the-manager-reachable) | A DNS name pointing at the host; ports 80 and 443 open |
| `tunnel` | `tunnel` (cloudflared) | See [Make the manager reachable](#make-the-manager-reachable) | A Cloudflare named tunnel and its token |
| `intelligence` | `intel-worker` | `docker compose --project-directory "$DF_HOME" --profile intelligence up -d intel-worker` | TAXII collections in **Settings, Threat intel** |
| `ai` | `ai-worker` | `docker compose --project-directory "$DF_HOME" --profile ai up -d ai-worker` | An AI provider in **Settings, AI**; see [AI Summaries](AI-Summaries). On Compose it also writes decoy replies, so it must run while they are on |
| `cloud` | `cloud-worker` | `docker compose --project-directory "$DF_HOME" --profile cloud up -d cloud-worker` | A connector in **Settings, Cloud connectors**; see [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires) |
| `dns` | `canary-dns` | See below | Delegate a zone and set the `DF_CANARY_DNS_*` variables |
| `email` | `canary-smtp` | `docker compose --project-directory "$DF_HOME" --profile email up -d canary-smtp` | `DF_CANARY_DNS_ZONE`, an MX record for the zone pointing at this host, and `DF_CANARY_SMTP_PUBLISH=<address>:25` |

A profile service that is not in `COMPOSE_PROFILES` is not started by a plain `docker compose up -d`: name the profile again whenever you recreate it.

### Enable DNS canary tokens

1. Pick a subdomain of a domain you control that is used for nothing else, such as `canary.example.com`.
2. At the parent zone add NS records for it, plus a glue A record when the name server is inside the new zone:

   ```
   canary.example.com.        3600  IN  NS  ns1.canary.example.com.
   ns1.canary.example.com.    3600  IN  A   203.0.113.10
   ```

3. Put the variables in `$DF_HOME/.env`:

   ```sh
   DF_CANARY_DNS_ZONE=canary.example.com
   DF_CANARY_DNS_NS=ns1.canary.example.com
   DF_CANARY_DNS_NS_ADDRESS=203.0.113.10
   DF_CANARY_DNS_PUBLISH=203.0.113.10:53
   ```

4. Recreate the manager (it needs the zone too) and start the responder:

   ```sh
   docker compose --project-directory "$DF_HOME" up -d manager
   docker compose --project-directory "$DF_HOME" --profile dns up -d canary-dns
   ```

5. Open UDP port 53 to it in your firewall, only as widely as the delegation needs, and rate-limit that port at the firewall, as you would for any authoritative DNS server.
6. Check from outside with `dig +trace <ident>.canary.example.com`: the last step should come from your address with status NOERROR and an SOA in the authority section.

Without `DF_CANARY_DNS_ZONE`, `canary-dns` exits 1 with one line and stops after at most 5 restarts.

## Logs

| Task | Command |
|---|---|
| All services | `docker compose --project-directory "$DF_HOME" logs` |
| One service, following | `docker compose --project-directory "$DF_HOME" logs -f worker` |

What to look for where:

| Log | Tells you |
|---|---|
| `manager` | The cause of a `Server error` answer; a full canary recording queue; hits dropped over quota; events a sensor sent that were refused, with the reason (`Refused events from sensor NAME: ...`), such as a clock that is off. Its last 200 warnings and errors are also in **Download diagnostics** |
| `worker` | The cause of a report's `Render failed`; an AI profile field that does not validate; custom detections turned off for running out of time |
| `enrich-worker` | Downloads of the open GeoIP, network and blocklist data |
| `fetch-worker` | Payloads fetched or refused |
| `backup` | What each backup did, and its error |
| `sensor` | That the manager refused the sensor's key (logged once): its decoys are stopped until the key is accepted |
| `caddy` | Certificate requests to Let's Encrypt |
| `cloud-worker` | The field behind a connector's `Config invalid`; a fault in a connector |
| `ai-worker` | Why a summary could not be generated; its decoy reply relay |
| `canary-dns` | A failed reload of the token list (logged once, with the recovery once) |

Secrets are never logged. The worker drops the HTTP client's request lines from its log because a Slack or Teams URL is itself a secret, and canary request data is never written to the log: a failure is logged by its error class only. The `cowrie` service has logging turned off.

On an endpoint, the Windows agent service writes `agent.log` in its state directory.

## Issue a new setup code

Only while no organization administrator exists:

```sh
docker compose --project-directory "$DF_HOME" -f "$DF_HOME/compose.yaml" \
  run --rm manager --config /config/manager.toml setup-code
```

The code is valid for 24 hours, works once and replaces any earlier code. The command refuses once an administrator exists or setup is complete. If you are locked out after that, grant the role to an existing user on the host instead:

```sh
docker compose --project-directory "$DF_HOME" -f "$DF_HOME/compose.yaml" \
  run --rm manager --config /config/manager.toml grant USER --org-role mssp_admin
```

## Reset a second factor

Every local account signs in with a second factor. When someone loses theirs, an MSSP admin uses **Settings, Sign-in, Reset second factor**. When no administrator can sign in, reset one on the host:

```sh
docker compose --project-directory "$DF_HOME" -f "$DF_HOME/compose.yaml" \
  run --rm manager --config /config/manager.toml mfa-reset USERNAME
```

It removes that account's factors and recovery codes and ends its sessions; its next password sign-in sets a new factor. It is audited as `mfa.reset`.

## Edit configuration files

Most settings are on **Settings** in the console: no file and no restart. Edit `manager.toml` only for `secret_file`, `[postgres]`, or to pin a value so that the console cannot change it. A value in the file is shown locked in the console, and a table in the file locks the whole section.

Everything under `manager/`, `sensor/` and `out/` belongs to uid 10001, mode 0700 and 0600.

With `sudo`:

```sh
sudo "${EDITOR:-vi}" "$DF_HOME/manager/manager.toml"
```

Without `sudo`, copy the file out through a root container, edit the copy, and put it back with the right owner and mode:

```sh
docker run --rm --user 0 --entrypoint cat -v "$DF_HOME/manager:/m:ro" "$IMAGE" /m/manager.toml > manager.toml
"${EDITOR:-vi}" manager.toml
docker run --rm -i --user 0 --entrypoint sh -v "$DF_HOME/manager:/m" "$IMAGE" \
  -c 'cat > /m/manager.toml && chown 10001:10001 /m/manager.toml && chmod 600 /m/manager.toml' < manager.toml
rm manager.toml
```

Then restart what reads the file:

```sh
docker compose --project-directory "$DF_HOME" restart manager worker
```

Also restart `enrich-worker`, `ai-worker`, `cloud-worker`, `fetch-worker` or `intel-worker` if they run, and `sensor` after a sensor change. `sensor/sensor.toml` is edited the same way.

## Add or replace a secret file

Secrets typed in the console are stored encrypted in the database and need no file. For a profile or connector kept in `manager.toml`, a secret is a file in `manager/` named by a `*_file` field. Write it through a root container so that it gets the right owner and mode:

```sh
docker run --rm -i --user 0 --entrypoint sh -v "$DF_HOME/manager:/m" "$IMAGE" \
  -c 'cat > /m/soc-hook.secret && chown 10001:10001 /m/soc-hook.secret && chmod 600 /m/soc-hook.secret' < soc-hook.secret
rm soc-hook.secret
```

If the profile names a subdirectory such as `secrets/ai-key`, create that directory first with the same owner, mode 0700.

## Rotate secrets

| Secret | How to rotate | Restart needed |
|---|---|---|
| A destination's secret (webhook secret, chat URL, SMTP password, routing or API key, PSA key) | In the console: type it again in **Settings, Destinations**; destinations saved with the profile take up the new secret, with no need to save them again. In a file: replace the file's content; the worker reads it each time it sends | No |
| An AI provider key | Type it again in **Settings, AI**, or replace the file's content. The key is read for each call | No |
| A cloud connector's reader credential | Type it again in **Settings, Cloud connectors**, or replace the file's content. The cloud worker reads it at each poll, so it is picked up within a minute | No |
| A feed token | Revoke it in **Settings, Threat intel, Feed tokens** and create another; give the firewall or MISP the new one | No |
| A sensor's key | `rotate NAME --out FILE` on the host, or generate the deployment kit again with replace in the console; then overwrite `sensor.key` on the sensor host, owned by uid 10001 with mode 0600. The old key stops working at once. The running sensor re-reads the file | No |
| An agent's credential | Revoke the agent on the client page, then enrol the host again by hand with a new token and `enroll --force` (the install command refuses a host that is already enrolled) | |
| An API token | The user revokes it in a browser session and creates another | |
| An enrolment token | Revoke it on the client page and issue another | |
| An AD forwarder's signing key | The key belongs to the token: disable the token, create a new `ad_user` token and install its forwarder script on every domain controller | |
| A honey credential's bait secret | Rotate it at the provider and create a new token. The playbook's `disable-honey-credential` action says to do this after a hit | |

## Add a destination profile

In the console (MSSP admin):

1. Open **Settings, Destinations** and add a profile from the form for its type. Its `*_file` fields take the secret itself, never a path on the host: a secret kept in a file is named in `manager.toml` (below). Saving needs a second factor used in the last 15 minutes; the console asks for one if needed. Add clients to restrict it to them, or sites for a site's record destination.
2. Save. Every process takes it up within 10 seconds.
3. Add a destination that uses it, on **Destinations** or the client's destinations page, and use **Send test**; see [Notifications and Integrations](Notifications-and-Integrations).

On the host instead:

1. Write the secret file (above).
2. Add a `[destination_profiles.NAME]` table to `manager.toml` with the type's fields; see [Configuration Reference](Configuration-Reference). Add `clients = [...]` to restrict it to clients, or `sites = [...]` for a site's record destination. A `[destination_profiles]` table in the file locks the console's profiles.
3. Restart the manager and the worker.
4. Tell the administrator the profile's name.

To change a profile's endpoint later: change it, and have each destination that uses it saved again. A destination keeps the profile's values as they were when it was last saved.

To withdraw a profile: disable the destinations that use it first. Removing a profile does not stop them.

Leave `allow_private` and `allow_http` off unless the destination really is on a private address or plain HTTP.

## Add a cloud connector

1. Create the read-only reader at the provider; see [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires).
2. In **Settings, Cloud connectors** (MSSP admin), add the connector with its client, type and the provider's fields, and paste the reader's credential. On the host instead: write the credential file under `manager/` and add a `[cloud.NAME]` block to `manager.toml`.
3. Start the cloud worker (and restart it after a change to the file):

   ```sh
   docker compose --project-directory "$DF_HOME" --profile cloud up -d cloud-worker
   ```

5. On the client page, the connector moves from Not polled yet to OK after its first successful poll. Connectors are polled once a minute.
6. Test it with a harmless call from the honey credential and wait for the finding.

Do not reuse a connector's name for another client or type: it fails with `Config invalid` until you give it a new name.

## Make the manager reachable

Tokens and agents must reach the manager at a public address. The default install listens on `127.0.0.1` only. Choose one way; [Reachability](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reachability.md) has the details.

**Caddy, on a new install.** Point an A or AAAA record at the host, open ports 80 and 443 to it, then:

```sh
curl -fsSL https://raw.githubusercontent.com/ahmadjehad2000/deceptionfield/v0.2.4-rc.2/install.sh | DF_PUBLIC_HOST=df.example.com sh
```

**Caddy, on an existing install.** Take `compose.yaml` and the `caddy/` folder from the release's `deploy/` into `$DF_HOME`, add `DF_ENTRY=caddy`, `DF_PUBLIC_HOST=df.example.com` and `public` in `COMPOSE_PROFILES` to `.env`, set the public address in **Settings, Reachability**, then `docker compose --project-directory "$DF_HOME" up -d`.

**Cloudflare Tunnel.** Create a named tunnel in the Cloudflare dashboard, give it a public hostname with the service `http://manager:18720`, then install with `DF_TUNNEL=1 DF_TUNNEL_TOKEN=... DF_PUBLIC_HOST=df.example.com` before `sh`. No port is opened. Every hit passes through Cloudflare.

**Your own TLS proxy.** Forward the token paths (`/c/`, `/d/`, `/k/`, `/l/`, `/m/`, `/a/`, `/t/`, `/w/`), agent sync (`/wire/`) and agent downloads (`/agent/download/`) to the manager port (`127.0.0.1:19720` by default). In **Settings, Reachability** set the public address, add the host name to the allowed host names, and turn on secure cookies.

Then run **Settings, Reachability, Run the self-test**.

A token hit through Caddy or the tunnel is credited to the caller: both are trusted proxies on a Compose install without a setting. Behind your own proxy, add its address under **Settings, Reachability, Trusted proxies**; the manager then takes the right-most `X-Forwarded-For` address, the one your proxy appended. `X-Forwarded-For` as received is kept as evidence.

## Health checks

| Check | How | Healthy when |
|---|---|---|
| The manager answers | `curl -fsS -o /dev/null http://127.0.0.1:19720/login/` | Exit 0. This is the check the installer waits on |
| Setup state | `curl -s http://127.0.0.1:19720/api/v1/setup` | `{"complete": true, "admin_created": true}` |
| The database | `docker compose --project-directory "$DF_HOME" ps postgres` | Healthy (its healthcheck runs `pg_isready`) |
| Services | `docker compose --project-directory "$DF_HOME" ps` | Every expected service is running |
| The bundled sensor | Open `http://127.0.0.1:19721/build-inventory` | The request appears as an observation in the console |
| Sensors and agents | The client monitoring page | `healthy`: last report under 30 seconds old |
| Deliveries | The client monitoring page, Delivery table | Not `failing` or `backlog` |
| A destination | **Send test** on the destinations page | `Test delivered`, or `Access confirmed` for a PSA |
| Cloud connectors | The client page | OK |
| Configuration and deployment | `run --rm manager --config /config/manager.toml check` | No `problem:` line and exit 0: no unapplied migration, every destination profile validates, every secret file can be read |
| The install as a whole | **Settings, Health and backups** | Every service reported within three minutes on the manager's version, no pending migration, enough disk, no delivery waiting over five minutes, a valid certificate, a passed reachability self-test and a backup less than a day old |
| Reachability | **Settings, Reachability, Run the self-test** | Every check passes |

Health in the console is derived live on each request, and the worker records each change for the health history and health notices; see [Monitoring and Client Portal](Monitoring-and-Client-Portal). For a support request, **Settings, Health and backups, Download diagnostics** gives a bundle without secrets.

## Backups

The `backup` service writes a daily archive of the database, `manager/` and the bundled sensor's `sensor.key` and `sensor.toml` to `$DF_HOME/backups`. `docker compose --project-directory "$DF_HOME" run --rm backup now` takes one at once. See [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades) for restoring.

## Remove the install

```sh
cd ~/deceptionfield && docker compose down -v
```

`-v` deletes the database volume. Omit it to keep your data.

To delete the install directory as well, including the `.installed` marker, remove it as root, because its files belong to uid 10001:

```sh
sudo rm -rf ~/deceptionfield
```

## See also

- [Configuration Reference](Configuration-Reference)
- [Command-Line Reference](Command-Line-Reference)
- [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades)
- [Troubleshooting](Troubleshooting)
- Repository docs: [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [canaries.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/canaries.md)
