# Backup, Restore and Upgrades

This page covers what to back up, the backup and restore procedures, updating an install to a new release, and the notes for each upgrade.

## Scheduled backups

Since 0.2.4 the `backup` service writes one archive a day to `$DF_HOME/backups`: `df-YYYYMMDDTHHMMSSZ.tar.gz`, holding the database (`pg_dump -Fc`), `manager/` with its secrets (`manager.key`, the database password, any key files) and `sensor/` (the bundled sensor's `sensor.key` and `sensor.toml`, whose credential the database holds; not its event queue), mode 0600, and `status.json` with the last result. Archives taken before 0.2.4rc2 hold no `sensor/`. Anyone with an archive can read everything the install holds: copy them off the host, encrypted.

- **Settings, Health and backups** sets how many to keep (14 by default) and the hour in UTC (02:00 by default), shows the last backup and its error, and has **Back up now** (taken within a minute).
- From the host: `docker compose run --rm backup now` takes one, `docker compose logs backup` shows what it did.

### Restore a scheduled backup

1. Stop everything but the database: `docker compose stop manager worker sensor ingress enrich-worker fetch-worker intel-worker ai-worker cloud-worker caddy tunnel` (the services you do not run are skipped).
2. Wait two minutes: the restore refuses while a service has reported in that time or holds a connection.
3. `docker compose run --rm backup restore df-20300101T020000Z.tar.gz` (an encrypted one ends in `.enc` and needs its key: `docker compose run --rm -v "$PWD/backup.key:/key:ro" backup restore FILE /key`). The database is replaced by the backup's (`pg_restore --clean`), and its password becomes the one in the backup's `manager/pg.pass`. The backup's `manager/` and `sensor/` are unpacked next to it in `backups/restore-.../`.
4. On the same host nothing else is needed. On a new host, install first, then copy that `manager/` over `$DF_HOME/manager` and that `sensor/` over `$DF_HOME/sensor` as root (both belong to uid 10001) before starting anything: the services read the database password from `manager/`, and the bundled sensor's key must be the one the restored database knows. Agents on other hosts keep their own keys and need nothing.
5. `docker compose up -d`, then run `migrate` if the backup is from an older version.

A sensor whose key the manager refuses stops its decoys and says so once in its log (`docker compose logs sensor`): copy the backup's `sensor/` as in step 4. A backup from 0.2.4rc1 has no `sensor/`; see [0.2.4rc1 to 0.2.4rc2](#024rc1-to-024rc2), step 11.

Test a restore before you need it, on another host. This procedure was run end to end on a new host with the real installer; the repository's `scripts/verify-restore.sh CHECKOUT WORKDIR` repeats that run (it installs, attacks the SSH decoy, backs up, destroys the stack, installs again and restores). For replicas and recovery points see [High availability](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/high-availability.md) and [Backups](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/backups.md). The manual steps below still work, for a one-off copy or an install without the service.

## What to back up

Two things, together:

| What | Where | Why |
|---|---|---|
| The PostgreSQL database | The `database` volume of the `postgres` service | All state: organization, clients, users, sensors, observations, findings, incidents, deliveries, tokens, reports, usage, the audit log |
| The state directories | `$DF_HOME/manager`, `$DF_HOME/sensor`, `$DF_HOME/out` | `manager.toml`, the manager's signing secret, the database password, every secret file, the sensor key and the sensor's spool |

`$DF_HOME/enrich` needs no backup: the enrich worker downloads it again. `$DF_HOME/captures` holds opt-in packet captures, encrypted under the signing secret and kept 14 days, and `$DF_HOME/samples` the payloads the fetch worker kept; back them up only if you need them to survive a restore. Settings made in the console are in the database; their secrets are encrypted under the signing secret, so keep the two together.

Back up the signing secret (`secret_file`) with the database, and restore the spool, the sensor key and the manager key together.

Also keep a copy of `$DF_HOME/.env` and `$DF_HOME/compose.yaml`. They hold no secrets and are readable by your own user. They are what tells Compose which image, ports and project name the install uses.

## Back up

The examples assume:

```sh
DF_HOME=$HOME/deceptionfield
IMAGE=$(. "$DF_HOME/.env" && echo "$DF_IMAGE:$DF_VERSION")   # the image this install runs
```

**1. Stop the ingress, the sensor and the worker. Leave PostgreSQL running.**

```sh
docker compose --project-directory "$DF_HOME" stop ingress sensor worker
```

Stop `enrich-worker`, `fetch-worker`, `ai-worker`, `cloud-worker`, `intel-worker`, `canary-dns` and `canary-smtp` as well if they run.

**2. Dump the database.**

```sh
umask 077
docker compose --project-directory "$DF_HOME" exec -T postgres pg_dump -U df -Fc deceptionfield > manager.dump
```

**3. Archive the state directories as root**, because they belong to uid 10001 (mode 0700 and 0600). With a root container, which writes a tarball you own:

```sh
docker run --rm --user 0 --entrypoint sh -v "$DF_HOME:/data:ro" -v "$PWD:/backup" "$IMAGE" \
  -c 'umask 077 && tar -czf /backup/service-state.tar.gz -C /data manager sensor out && chown "$1" /backup/service-state.tar.gz' _ "$(id -u):$(id -g)"
```

Or with `sudo`:

```sh
sudo tar -czf service-state.tar.gz -C "$DF_HOME" manager sensor out
```

**4. Start the services again.**

```sh
docker compose --project-directory "$DF_HOME" up -d
```

Both files hold secrets: `service-state.tar.gz` contains every key and password, and `manager.dump` contains client data and bait secrets. Store them accordingly.

Sensors and agents spool events while the manager is unreachable and deliver them afterwards, so a short stop loses nothing until a spool limit is reached.

## Restore

Restore the dump into a new, empty database, and restore the spool, the sensor key and the manager key together. Rehearse a restore on a spare host before you need one.

1. Install the same version on the target host (same image, same `.env`), so that `$DF_HOME` and an empty database exist. Stop everything except `postgres`.
2. Replace `manager/`, `sensor/` and `out/` with the contents of `service-state.tar.gz`, as root, keeping owner uid 10001 and the modes. The restored `manager/pg.pass` must match the password the database volume was created with; on a fresh volume, restore the state directories before PostgreSQL first starts, or keep the new install's `pg.pass`.
3. Restore the dump into an empty `deceptionfield` database:

   ```sh
   docker compose --project-directory "$DF_HOME" exec -T postgres \
     pg_restore --exit-on-error -U df -d deceptionfield < manager.dump
   ```

   The database a fresh install creates is not empty (the installer migrates and seeds it), so drop and recreate it first, or restore into a newly created volume before the manager has run.
4. Start the stack and check: the console opens, counts match, sensors and agents report, and a test send to a destination works.

The database and the state directories belong together: keep the manager's signing secret with the database, and restore the spool, the sensor key and the manager key as a set. If the sensor key is lost, issue a new one with `rotate`.

## Update an install

The console says when a newer release is out: administrators see its number beside the version in the header, and **Settings, Health and backups, Updates** has the commands. The worker asks GitHub once a day and sends nothing about your install; **Look for new versions** (`[updates] check = false`) turns it off, and **Where to look for new versions** asks a copy on your own network instead. The console does not upgrade by itself: it has no control of Docker, on purpose.

Read the release's entry in the [changelog](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md) first: it says whether the release changes the database and whether there is anything to do beyond the steps below.

### With the published image

1. Take a backup (above).
2. Set `DF_VERSION` in `$DF_HOME/.env` to the new release's image tag, for example `DF_VERSION=0.2.5-hotfix`.
3. Pull the image, run `migrate`, and recreate the services:

   ```sh
   cd "$DF_HOME"
   docker compose pull
   docker compose stop manager worker
   docker compose run --rm manager --config /config/manager.toml migrate
   docker compose up -d
   ```

`migrate` is safe to run when a release has no database change: it applies nothing.

### From a checkout

1. Take a backup (above).
2. Build the new image from the release you want:

   ```sh
   git fetch --tags
   git checkout v0.2.5-hotfix
   docker build -t deceptionfield:dev .
   ```

3. Stop the manager and the workers, run `migrate`, then recreate the services:

   ```sh
   docker compose --project-directory "$DF_HOME" stop manager worker
   docker compose --project-directory "$DF_HOME" \
     run --rm manager --config /config/manager.toml migrate
   docker compose --project-directory "$DF_HOME" up -d --force-recreate
   ```

Running the installer again does not update anything: it never changes a finished install.

### Agents

From 0.2.4 on, agents update themselves to the version their manager bundles: an agent fetches the new binary, checks its SHA-256 against the manager's list, swaps it in and restarts, and puts its previous binary back if the new one does not sync within 5 minutes or 3 starts. It is on by default; turn it off for everyone in **Settings, Agents, Update agents automatically**, or pause it for one client in that client's **Agents** section. To hold agents at their version through a manager upgrade, turn it off before you upgrade.

Agents older than 0.2.4 are updated by hand once: stop the agent, replace the binary, start it. The agent keeps its state and its enrolment. On Windows: `Stop-Service DeceptionfieldAgent`, replace `deceptionfield-agent.exe` in its folder (`%ProgramFiles%\Deceptionfield` by default), `Start-Service DeceptionfieldAgent`.

A rebuilt release of the same version is not offered to agents: replace those by hand in the same way.

The Docker sensor is updated with its image, not this way.

## Notes for each upgrade

### 0.2.5 to 0.2.5-hotfix

0.2.5 does not announce this release: it cannot read the name. The [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#upgrading-from-025) has the whole list.

1. **Back up**: `docker compose run --rm backup now`.
2. Run the new `install.sh` again for the deploy files, set `DF_VERSION=0.2.5-hotfix` in `.env`, then `docker compose pull`, `docker compose run --rm manager --config /config/manager.toml migrate` (0063 and 0064) and `docker compose up -d`.
3. **With a Cloudflare tunnel**, change its service to `http://public:18720`: the old address publishes the console too.
4. **Agents** update themselves, a few first and the rest a day later.
5. **On every Linux host, once**: `sudo deceptionfield-agent service install`, so that its decoys can run without rights.
6. Consider a second admin, encrypted backups and the audit log in your SIEM. They wait for you.

### 0.2.4 to 0.2.5

From either build of 0.2.4. Your decoys go on as they are. The [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#upgrading-from-024) has the whole list.

1. **Decide about old hits first.** A site or client at its limit now forgets the least important hits by itself, from the first new one on. If you must keep everything, raise the limit or send the hits to a SIEM or an archive before you upgrade.
2. **Back up**: `docker compose run --rm backup now`.
3. Run the new `install.sh` again for the deploy files, set `DF_VERSION=0.2.5` in `.env`, then `docker compose pull`, `docker compose run --rm manager --config /config/manager.toml migrate` (0061 and 0062) and `docker compose up -d`.
4. **Agents** of either build update themselves within a minute, unless updates are off.
5. **A clean-up job of your own** can go: set the same days as **How long hits are kept** on the client's Settings tab, wait a day, compare, then remove it.
6. **Off until you turn it on**: reach checks by schedule, passwords planted at other clients, keeping hits for a number of days.

**Rolling back**: first disable bait secrets and buckets and take `https` listeners out of agents' plans, which 0.2.4 does not know. Then restore the backup with `DF_VERSION=0.2.4`. Agents can stay at 0.2.5.

### The first build of 0.2.4 to the second

0.2.4 was published a second time under the same number. **Settings, Health and backups, Updates** shows the build you run. It names the person and the file in a file alert, stops decoys calling their Windows domain `DEFAULT`, lets you choose a server's system and a bait key's folder, and holds 128 decoys on one agent ([CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#the-second-build-of-024)).

1. **Back up**: `docker compose run --rm backup now`.
2. `docker compose pull`, `docker compose run --rm manager --config /config/manager.toml migrate` (0060, which only keeps the domain your decoys claim), `docker compose up -d`.
3. **Replace each agent by hand**: they take an update only when its version is higher.
4. If **Decoy identity** on a client's page says that the domain is `DEFAULT`, type your own.
5. A SIEM rule that matches the exact title of a file finding needs a change: it now ends with the file's name.

### 0.2.4rc2 to 0.2.4

0.2.4 is the final release: image tag `0.2.4`, Git tag `v0.2.4`. Nothing your decoys do changes until you set it, except where they answered wrongly. Read the release's [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#upgrading-from-024rc2) first. Then:

1. **Back up**: `docker compose run --rm backup now`.
2. **Take the deploy files**: run the new `install.sh` again. It changes nothing of yours, names each file that differs and writes the release's beside it as `FILE.new`. Put your own changes in `compose.override.yaml`, which no upgrade touches, then run it with `DF_UPDATE_FILES=1`; it keeps a copy of each file it replaces.
3. Set `DF_VERSION=0.2.4` in `.env`, then `docker compose pull`, `docker compose run --rm manager --config /config/manager.toml migrate` and `docker compose up -d`. The migrations are 0057 to 0060. If nothing may go out from this host, put `[updates]` with `check = false` in `manager.toml` first: the worker now asks GitHub once a day for new releases.
4. **Agents** update themselves within a minute. On each Linux host run `sudo deceptionfield-agent service install` once: see [The Linux service](Deploying-Agents-and-Sensors#the-linux-service).
5. **SIEM parsers and rules**: records gain `actor`, `planted`, `token`, `repeats` and `finding`; lines of a new kind say when a decoy or sensor dies; a planted credential's title ends with *(stolen from HOST)*.
6. **MySQL and HL7 decoys answer differently**, and correctly: see the CHANGELOG.
7. **`healthy` means a report in the last 90 seconds**, and an agent that serves no port counts as an endpoint, so coverage may move.
8. **An SSH listener in an agent's plan starts serving.** It was refused before.

### 0.2.4rc1 to 0.2.4rc2

0.2.4rc2 is the second release candidate: image tag `0.2.4-rc.2`, Git tag `v0.2.4-rc.2`, package version `0.2.4rc2`. It fixes every known issue of 0.2.4rc1 and adds no feature. Read the release's [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#upgrading-from-024rc1) first. Then:

1. **Back up**: `docker compose run --rm backup now`.
2. **Take the release's `deploy/compose.yaml` and `deploy/backup.sh` into `$DF_HOME`.** They add the `ai` network, widen the `public` network (Compose recreates it on `up`), and give the backup service the bundled sensor's folder.
3. Set `DF_VERSION=0.2.4-rc.2` in `.env`, then `docker compose pull`, `docker compose run --rm manager --config /config/manager.toml migrate` and `docker compose up -d`. The migrations are 0054 (repair destinations whose secret 0.2.4rc1 dropped), 0055 (sign-in failures) and 0056 (heartbeats).
4. **Settings changes need a recent second factor.** A script that changed settings with an API token now gets 403 `step_up_required`: change those settings in the console, or pin them in `manager.toml`.
5. **A `*_file` path typed into the console** in 0.2.4rc1 is no longer read: such a destination's deliveries say so. Enter the secret itself in the console, or name the file in `manager.toml`.
6. **Decoy replies from a self-hosted model need the `ai-worker`**: add `ai` to `COMPOSE_PROFILES` in `.env`, then `docker compose up -d`.
7. **Trusted proxies.** On Compose, Caddy and the tunnel are trusted without a setting. Remove any workaround you put in front of token traffic, and keep only your own proxies in **Settings, Reachability, Trusted proxies**.
8. **Clocks.** Agents and sensors whose clock is more than 10 minutes off have their events refused; the sensor's status shows its clock skew. Set their clocks (NTP).
9. **Command-line scripts.** Commands now print a line saying what they changed, failures are one `error:` line with exit 1, and `client quota` refuses 0. See [Command-Line Reference](Command-Line-Reference).
10. **Agents of 0.2.4rc1 update themselves** to 0.2.4rc2 unless updates are off. The new default decoys (`/.env`, `/.git/config`) go only into new plans.
11. **A backup from 0.2.4rc1 restored on a new host** has no `sensor/`. After the restore, in `$DF_HOME` with `DF_HOME` set as above, give the bundled sensor (named `build`) a new key, put it in place of the old one and restart the sensor:

    ```sh
    docker compose run --rm -v "$DF_HOME/sensor:/sensor" manager --config /config/manager.toml rotate build --out /sensor/sensor.key.new
    sudo mv "$DF_HOME/sensor/sensor.key.new" "$DF_HOME/sensor/sensor.key"
    docker compose restart sensor
    ```

    Backups taken by 0.2.4rc2 hold the key.

### 0.2.3 to 0.2.4rc1

0.2.4rc1 was the first release candidate: image tag `0.2.4-rc.1`, Git tag `v0.2.4-rc.1`, package version `0.2.4rc1`. Read the release's [CHANGELOG](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md#upgrading-from-023) first. To go from 0.2.3 straight to 0.2.4rc2, follow these steps with `DF_VERSION=0.2.4` and the 0.2.4rc2 release's files (`migrate` then applies 0035 to 0056), and read [0.2.4rc1 to 0.2.4rc2](#024rc1-to-024rc2) for what changed since. Then:

1. **Decide on research capture first.** After the upgrade every deployment captures for research (user names, passwords encrypted, commands, sessions, kept 30 days) unless you say otherwise. To keep 0.2.3's behaviour, add `[capture]` with `default = "standard"` to `manager/manager.toml` before restarting, or switch single deployments to Standard on the client page afterwards. If you run decoys for clients, check this against your contracts and data-processing terms.
2. **Every account sets a second factor at its next sign-in**, the administrator included: have an authenticator app or a passkey ready. A locked-out administrator is reset on the host with `mfa-reset USERNAME`.
3. **Hold agents if you need to.** Agents of 0.2.4 update themselves. To keep them at their version, turn off **Settings, Agents, Update agents automatically** right after the upgrade, before you replace any agent, or pin it beforehand with `[agents] auto_update = false` in `manager.toml`.
4. Back up, set `DF_VERSION=0.2.4-rc.1` in `.env`, then `docker compose pull`, run `migrate` (migrations 0035 to 0053) and `docker compose up -d`, as above.
5. **New folders.** In `$DF_HOME`, create them and hand them to the container user, then take the release's `deploy/compose.yaml`, `backup.sh` and `cowrie-persona.sh` into `$DF_HOME`:

   ```sh
   mkdir -p enrich captures backups && sudo chown 10001:10001 enrich captures backups
   docker compose up -d
   ```

   This starts the `enrich-worker` and the `backup` service. Source profiles appear a few minutes after the `enrich-worker` starts; to keep enrichment off, set `[enrich] enabled = false`. Reverse DNS needs the `fetch` profile.
6. **Give Cowrie its own identity** (if you run the SSH decoy): `sh cowrie-persona.sh cowrie.env` in `$DF_HOME`, then `docker compose up -d cowrie`. Until then Cowrie answers with its stock host name and versions.
7. **Payload fetching stays off on an upgraded host.** To turn it on: create `samples/` for uid 10001 (`sudo chown 10001:10001 samples`), turn on **Settings, Payload fetching, Fetch payloads** (or `[fetch] enabled = true`), add `fetch` to `COMPOSE_PROFILES` in `.env`, then `docker compose up -d`.
8. **Replace 0.2.3 agents by hand once** to get protocol decoys, decoy hosts, the poison watch, health, packet capture and automatic updates. Enrolled agents keep running and keep their decoys until then.
9. **Make tokens reachable.** Take the release's `caddy/` folder for Caddy, or set up a Cloudflare Tunnel, and run the self-test in **Settings, Reachability**; see [Operations Runbook](Operations-Runbook#make-the-manager-reachable). Update `ingress.conf` from the release if you want the loopback SSH decoy port (19722).
10. **Old bookmarks** of the server-rendered pages redirect into the console. Scripts that read those HTML pages must use `/api/v1/operations/` instead.
11. **Email tokens** need `DF_CANARY_DNS_ZONE`, an MX record and `email` in `COMPOSE_PROFILES`. The web app trap needs the manager reachable from the application at its public address.
12. **Packet capture stays off** on every agent until an MSSP admin turns it on. Run the setup script from the agent's **Setup** tab first.
13. Each sensor's decoys claim new versions and names at their next sync. A client's own monitoring of the decoys may notice this once.

Settings you kept in `manager.toml` keep working and are shown locked in the console. To manage one in the console, remove it from the file and restart.

### 0.2.2 to 0.2.3

A hotfix. No database change and no change to the agent: update the manager image as above. Install commands and RMM scripts generated by a 0.2.3 manager no longer report a false failure on Windows hosts with no scheduled task from an earlier agent; generate them again for hosts you have not deployed yet.

### 0.2.1 to 0.2.2

- **The database objects are renamed.** The first `migrate` on a 0.2.1 database renames every table, sequence, index, constraint, trigger and trigger function to the product's name, in one transaction and before anything else. No row is rewritten, a failure leaves the database as it was, and the command prints how many objects it renamed. `setup` runs the same step.
- **Rolling back needs the backup.** A 0.2.1 image cannot run against an upgraded database. To go back, restore the backup; do not run 0.2.1's `migrate` or `setup` against the upgraded database.
- **The old names are gone.** The `rusefield` command, `rusefield-verify-update` and the `RUSEFIELD_CONFIG` variable were removed. Use `deceptionfield`, `deceptionfield-verify-update` and `DECEPTIONFIELD_CONFIG`.
- **Agents keep reporting.** A 0.2.1 agent sends no request detail and, on Windows, reports no file opens; replace it with the current binary to get both.
- **Three things do not carry over:** a decoy web session open during the upgrade starts again, a commissioning check link issued before the upgrade must be issued again, and a saved link or search for a finding by its old reference must use `DF-<id>`.
- API clients that read `timeline[].evidence`, or a token's label as a viewer, should read the API changes in the changelog.

### Releases before 0.2.1

Earlier releases are not supported and have no upgrade path in the current documentation. Install the current release and set it up again, or open an issue if you need to move data from an earlier install.

## See also

- [Operations Runbook](Operations-Runbook)
- [Configuration Reference](Configuration-Reference)
- [Roadmap](Roadmap)
- Repository docs: [backups.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/backups.md), [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [high-availability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/high-availability.md), [CHANGELOG.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md)
