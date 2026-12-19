# Operations Runbook

This page covers the routine host tasks: starting and stopping the stack, enabling the optional services, reading logs, issuing a new setup code, editing configuration, rotating secrets, adding a destination profile or cloud connector, and checking health.

## Conventions

The examples assume:

```sh
DF_HOME=$HOME/deceptionfield
IMAGE=deceptionfield:dev          # $DF_IMAGE:$DF_VERSION from $DF_HOME/.env
```

Compose commands either run from inside `$DF_HOME` or name it with `--project-directory "$DF_HOME"`. Compose reads `$DF_HOME/.env` either way.

## Start, stop, restart

| Task | Command |
|---|---|
| Start everything that is enabled by default | `docker compose --project-directory "$DF_HOME" up -d` |
| Stop the stack, keep data | `docker compose --project-directory "$DF_HOME" stop` |
| Restart the services that read `manager.toml` | `docker compose --project-directory "$DF_HOME" restart manager worker` |
| Restart the sensor after a sensor change | `docker compose --project-directory "$DF_HOME" restart sensor` |
| See what is running | `docker compose --project-directory "$DF_HOME" ps` |
| Apply a change to `.env` | `docker compose --project-directory "$DF_HOME" up -d` |

The default services (`postgres`, `manager`, `worker`, `sensor`, `ingress`) restart unless stopped, so they come back after a host reboot once Docker starts.

A clean stop matters for `canary-dns`: on `docker compose stop` it spends up to 5 seconds recording queued hits first. A hard kill loses them.

## Optional services

Optional services are Compose profiles. Name the profile to start one.

| Service | Start it | Before you start it |
|---|---|---|
| SSH decoy (`cowrie`) | `docker compose --project-directory "$DF_HOME" --profile ssh up -d cowrie` | Then set `cowrie_host = "cowrie"` and `cowrie_port = 2222` in `sensor/sensor.toml` and restart the sensor |
| TAXII export (`intel-worker`) | `docker compose --project-directory "$DF_HOME" --profile intelligence up -d intel-worker` | |
| AI summaries (`ai-worker`) | `docker compose --project-directory "$DF_HOME" --profile ai up -d ai-worker` | Add an `[ai.<name>]` provider to `manager.toml`; see [AI Summaries](AI-Summaries) |
| Cloud connectors (`cloud-worker`) | `docker compose --project-directory "$DF_HOME" --profile cloud up -d cloud-worker` | Add a `[cloud.NAME]` block to `manager.toml`; see [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires) |
| DNS canary tokens (`canary-dns`) | See below | Delegate a zone and set the `DF_CANARY_DNS_*` variables |

A plain `docker compose up -d` does not start profile services. Name the profile again whenever you recreate one.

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

5. Open UDP port 53 to it in your firewall, only as widely as the delegation needs, and put a rate limit on that port in front of it. `canary-dns` has no per-source rate limit of its own, and its replies are larger than the queries (roughly 4 times), so a forged source address can reflect some traffic.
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
| `manager` | The cause of a `Server error` answer; a full canary recording queue; hits dropped over quota |
| `worker` | The cause of a report's `Render failed`; an AI profile field that does not validate |
| `cloud-worker` | The field behind a connector's `Config invalid`; a fault in a connector |
| `ai-worker` | Why a summary could not be generated |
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

## Edit configuration files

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

Also restart `ai-worker`, `cloud-worker` or `intel-worker` if they run, and `sensor` after a sensor change. `sensor/sensor.toml` is edited the same way.

## Add or replace a secret file

A secret is a file in `manager/` named by a `*_file` field. Write it through a root container so that it gets the right owner and mode:

```sh
docker run --rm -i --user 0 --entrypoint sh -v "$DF_HOME/manager:/m" "$IMAGE" \
  -c 'cat > /m/soc-hook.secret && chown 10001:10001 /m/soc-hook.secret && chmod 600 /m/soc-hook.secret' < soc-hook.secret
rm soc-hook.secret
```

This is the same pattern the install document uses for `manager.toml`. If the profile names a subdirectory such as `secrets/ai-key`, create that directory first with the same owner, mode 0700.

## Rotate secrets

| Secret | How to rotate | Restart needed |
|---|---|---|
| A destination's secret (webhook secret, chat URL, SMTP password, routing or API key, PSA key) | Replace the file's content. The worker reads the file each time it sends | No |
| An AI provider key | Replace the file's content. The key is read for each call | No |
| A cloud connector's reader credential | Replace the file's content. The cloud worker reads it at each poll, so it is picked up within a minute | No |
| A sensor's key | `rotate NAME --out FILE` on the host, or generate the deployment kit again with replace in the console; then overwrite `sensor.key` on the sensor host, owned by uid 10001 with mode 0600. The old key stops working at once. The running sensor re-reads the file | No |
| An agent's credential | Revoke the agent on the client page, then enrol the host again by hand with a new token and `enroll --force` (the install command refuses a host that is already enrolled) | |
| An API token | The user revokes it in a browser session and creates another | |
| An enrolment token | Revoke it on the client page and issue another | |
| An AD forwarder's signing key | The documents describe no rotate action. The key belongs to the token: disable the token, create a new `ad_user` token and install its forwarder script on every domain controller | |
| A honey credential's bait secret | Rotate it at the provider and create a new token. The playbook's `disable-honey-credential` action says to do this after a hit | |

The documents describe no procedure for rotating the manager's signing secret (`secret_file`) or the database password (`pg.pass`); see [Known Limits](Known-Limits).

## Add a destination profile

1. Write the secret file (above).
2. Add a `[destination_profiles.NAME]` table to `manager.toml` with the type's fields; see [Configuration Reference](Configuration-Reference). Add `clients = [...]` to restrict it to clients, or `sites = [...]` for a site's record destination.
3. Restart the manager and the worker.
4. Tell the administrator the profile's name. They add a destination in the console and use **Send test**; see [Notifications and Integrations](Notifications-and-Integrations).

To change a profile's endpoint later: edit it, restart the manager and the worker, and have the destination saved again in the console. A destination keeps the profile's values as they were when it was last saved.

To withdraw a profile: disable the destinations that use it first. Removing a profile does not stop them.

Leave `allow_private` and `allow_http` off unless the destination really is on a private address or plain HTTP.

## Add a cloud connector

1. Create the read-only reader at the provider; see [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires).
2. Write its credential file under `manager/`.
3. Add a `[cloud.NAME]` block to `manager.toml` with `type`, `client` and the provider's fields.
4. Start or restart the cloud worker:

   ```sh
   docker compose --project-directory "$DF_HOME" --profile cloud up -d cloud-worker
   docker compose --project-directory "$DF_HOME" restart cloud-worker
   ```

5. On the client page, the connector moves from Not polled yet to OK after its first successful poll. Connectors are polled once a minute.
6. Test it with a harmless call from the honey credential and wait for the finding.

Do not reuse a connector's name for another client or type: it fails with `Config invalid` until you give it a new name.

## Expose the manager

1. Put your own TLS reverse proxy in front of the manager port (`127.0.0.1:19720` by default).
2. In `manager.toml` set `secure_cookies = true`, add the public host name to `hosts`, and set `public_url`.
3. Restart the manager and the worker.

Canary URL hits record the address that connected to the manager. Behind a proxy that is the proxy's address: there is no trusted-proxy setting yet.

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
| Configuration | `run --rm manager --config /config/manager.toml check` | No errors |

Health in the console is derived on request and has no history or alerting; see [Monitoring and Client Portal](Monitoring-and-Client-Portal).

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
