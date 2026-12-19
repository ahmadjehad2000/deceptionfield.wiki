# Backup, Restore and Upgrades

This page covers what to back up, the documented backup commands, what the documents say about restoring, updating a 2.0 install built from a checkout, and upgrading from 1.x.

## What to back up

Two things, together:

| What | Where | Why |
|---|---|---|
| The PostgreSQL database | The `database` volume of the `postgres` service | All state: organization, clients, users, sensors, observations, findings, incidents, deliveries, tokens, reports, usage, the audit log |
| The state directories | `$DF_HOME/manager`, `$DF_HOME/sensor`, `$DF_HOME/out` | `manager.toml`, the manager's signing secret, the database password, every secret file, the sensor key and the sensor's spool |

Back up the signing secret (`secret_file`) with the database, and restore the spool, the sensor key and the manager key together.

Also keep a copy of `$DF_HOME/.env` and `$DF_HOME/compose.yaml`. They hold no secrets and are readable by your own user. The documents do not list them in the backup; they are what tells Compose which image, ports and project name the install uses.

## Back up

This is the procedure in the repository's configuration document.

The examples assume:

```sh
DF_HOME=$HOME/deceptionfield
IMAGE=deceptionfield:dev          # $DF_IMAGE:$DF_VERSION from $DF_HOME/.env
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

The documents say this much, and no more:

> Restore the dump into a new empty database with `pg_restore --exit-on-error`, and restore the spool, sensor key and manager key together. Test a restore before you need it.

There is no step-by-step restore procedure in the project's documents and none is tested by the project. The outline below is general PostgreSQL and Docker practice applied to this layout, **not a tested procedure of the project**. Rehearse it on a spare host before you depend on it.

1. Install the same version on the target host (same image, same `.env`), so that `$DF_HOME` and an empty database exist. Stop everything except `postgres`.
2. Replace `manager/`, `sensor/` and `out/` with the contents of `service-state.tar.gz`, as root, keeping owner uid 10001 and the modes. The restored `manager/pg.pass` must match the password the database volume was created with; on a fresh volume, restore the state directories before PostgreSQL first starts, or keep the new install's `pg.pass`.
3. Restore the dump into an empty `deceptionfield` database:

   ```sh
   docker compose --project-directory "$DF_HOME" exec -T postgres \
     pg_restore --exit-on-error -U df -d deceptionfield < manager.dump
   ```

   The database a fresh install creates is not empty (the installer migrates and seeds it), so drop and recreate it first, or restore into a newly created volume before the manager has run.
4. Start the stack and check: the console opens, counts match, sensors and agents report, and a test send to a destination works.

The database and the state directories belong together: the documents say to keep the manager's signing secret with the database and to restore the spool, the sensor key and the manager key as a set. If the sensor key is lost, issue a new one with `rotate`.

## Update a 2.0 install built from a checkout

No release or image is published yet, so an update means rebuilding the image from a newer checkout. The contributing guide gives the rebuild-and-recreate commands for a stack run from a checkout:

```sh
git pull
docker build -t deceptionfield:dev .
docker compose --project-directory "$DF_HOME" up -d --force-recreate
```

The project's documents do not describe a 2.0-to-2.0 upgrade procedure, including when to run `migrate`. As general practice, not a documented procedure:

1. Take a backup first (above).
2. Rebuild the image.
3. Stop the manager and the workers, run `migrate`, then recreate the services:

   ```sh
   docker compose --project-directory "$DF_HOME" stop manager worker
   docker compose --project-directory "$DF_HOME" -f "$DF_HOME/compose.yaml" \
     run --rm manager --config /config/manager.toml migrate
   docker compose --project-directory "$DF_HOME" up -d --force-recreate
   ```

Running the installer again does not update anything: it never changes a finished install.

Agents are updated separately: stop the agent, replace the binary, start it. There is no auto-update.

## Upgrade from 1.x

deceptionfield was formerly Rusefield. 2.0 keeps the 1.x tables and data and adds to them. In-place upgrade tooling for whole installations is planned for the final 2.0 release; until then treat the upgrade document as the compatibility reference, and **test on a copy first**. The path is untested on production data.

### What changes

| 1.x | 2.0 |
|---|---|
| `rusefield` command | `deceptionfield` (the old command still works as an alias) |
| `RUSEFIELD_CONFIG` | `DECEPTIONFIELD_CONFIG` (the old name is still read when the new one is unset) |
| Reviewing a finding | Findings are grouped into incidents; people acknowledge and resolve incidents. The review form and `/findings/<id>/review/` are removed |
| Finding disposition `open` or `reviewed` | `open`, `acknowledged` or `resolved`. `reviewed` becomes `acknowledged` |
| Exported records | Every record gains one key, `ocsf`. A strict Elasticsearch mapping must allow the new key before you upgrade, or records are rejected |

Unchanged on purpose: the configuration file format, sensor credentials and the wire protocol, so 1.x sensors keep reporting to a 2.0 manager.

### Before you upgrade

1. Back up the database and the sensor spool, enrolment key and manager key.
2. Once a release is published, verify the candidate release before you replace anything running; see [Security Model](Security-Model).
3. Record the current image digest so you can go back.

### Upgrade steps

1. **Stop the manager and workers.** Some migrations take a write lock while they backfill: one groups every existing finding into incidents in one pass, one rewrites the delivery table, and one builds an index on the observations table. Allow for it on a large database. Sensors spool meanwhile and deliver afterwards.
2. **Keep your 1.x Compose project name, PostgreSQL user and database name, and database volume exactly as they are**, and change only the `image:` lines to the new image. Do not replace your Compose file with the new `deploy/compose.yaml`: it uses a different project name, volume and credentials, so a stack started from it would come up with an empty database and look like data loss.
3. Run `deceptionfield --config manager.toml migrate`, then start the manager and worker.
4. Grant the organization administrator role to one of your existing users, because after `migrate` nobody holds it:

   ```sh
   deceptionfield --config manager.toml grant USER --org-role mssp_admin
   ```

5. Check the console: finding, observation and review counts should match your backup, and sensors should report. Every finding now belongs to an incident.

**Do not run `setup` on a production 1.x database.** It is for new installs and would create a site, a sensor and a user you do not want.

### After the upgrade

- Every existing site is under client `default` of organization `default`, in mode `single`. Every existing user keeps exactly their site roles.
- Client `default` gets a retention quota of 1,000,000 or the sum of your existing site quotas, whichever is larger, so ingest does not stop.
- To run several clients, switch with `deceptionfield org mode mssp`, then add clients with `client create`.
- The `[destinations]` in your configuration file are install-wide: every client's observations go to them. Review them, and existing site destinations, after you switch to MSSP mode.
- Nothing is sent to anyone until you add a notice destination. No notice is queued for incidents that already exist.
- Metering starts when the new worker first runs. The month of the upgrade stays incomplete in the usage export, and the first monthly report counts every incident made from 1.x findings, whatever their age.

### Roll back

After the upgrade's `migrate`, a 1.x binary cannot create sites. **To go back to 1.x, restore the database backup you took before the upgrade.** Anything recorded after the upgrade is lost unless you export it first.

Before you switch back:

1. Stop approvals, and finish or preserve the delivery queue.
2. Revert authored manifests to revisions the older version understands.
3. Let every sensor spool that holds events from the newer version drain through the newer manager.
4. Keep the database backup taken before the upgrade.

The upgrade document in the repository has the detail of each migration, including what reversing it loses.

## See also

- [Operations Runbook](Operations-Runbook)
- [Configuration Reference](Configuration-Reference)
- [Known Limits](Known-Limits)
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [upgrade-from-1x.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/upgrade-from-1x.md)
