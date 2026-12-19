# Backup, Restore and Upgrades

This page covers what to back up, the backup and restore procedures, updating an install to a new release, and the notes for each upgrade.

## What to back up

Two things, together:

| What | Where | Why |
|---|---|---|
| The PostgreSQL database | The `database` volume of the `postgres` service | All state: organization, clients, users, sensors, observations, findings, incidents, deliveries, tokens, reports, usage, the audit log |
| The state directories | `$DF_HOME/manager`, `$DF_HOME/sensor`, `$DF_HOME/out` | `manager.toml`, the manager's signing secret, the database password, every secret file, the sensor key and the sensor's spool |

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

Stop `ai-worker`, `cloud-worker`, `intel-worker` and `canary-dns` as well if they run.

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

Read the release's entry in the [changelog](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md) first: it says whether the release changes the database and whether there is anything to do beyond the steps below.

### With the published image

1. Take a backup (above).
2. Set `DF_VERSION` in `$DF_HOME/.env` to the new release, for example `DF_VERSION=0.2.3`.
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
   git checkout v0.2.3
   docker build -t deceptionfield:dev .
   ```

3. Stop the manager and the workers, run `migrate`, then recreate the services:

   ```sh
   docker compose --project-directory "$DF_HOME" stop manager worker
   docker compose --project-directory "$DF_HOME" -f "$DF_HOME/compose.yaml" \
     run --rm manager --config /config/manager.toml migrate
   docker compose --project-directory "$DF_HOME" up -d --force-recreate
   ```

Running the installer again does not update anything: it never changes a finished install.

### Agents

Agents are updated separately: stop the agent, replace the binary, start it. The agent keeps its state and its enrolment. On Windows: `Stop-Service DeceptionfieldAgent`, replace `deceptionfield-agent.exe` in its folder (`%ProgramFiles%\Deceptionfield` by default), `Start-Service DeceptionfieldAgent`.

## Notes for each upgrade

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
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [CHANGELOG.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/CHANGELOG.md)
