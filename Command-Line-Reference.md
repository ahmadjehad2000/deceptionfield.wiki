# Command-Line Reference

This page lists every `deceptionfield` command, with a one-line purpose and an example. It also lists the agent's own commands.

## How to run a command

On a Compose install the command runs inside a one-off `manager` container:

```sh
docker compose --project-directory "$HOME/deceptionfield" \
  run --rm manager --config /config/manager.toml setup-code
```

To keep the examples short, this page uses a shell function for that prefix:

```sh
dfctl() {
  docker compose --project-directory "$HOME/deceptionfield" \
    run --rm manager --config /config/manager.toml "$@"
}
```

So `dfctl setup-code` is the command above.

Things to know:

- `--config` is required for every command except `init`, `mcp-stdio` and `detections validate`.
- Commands that change tenancy or access act as a system actor (`cli:<user>`) and are written to the audit log.
- Each command that changes something prints one line saying what it changed. Archiving `default` works but prints a warning: it is the client the install was created with.
- Bad input (an unknown site, client or sensor, a value out of range, a missing file, an output file that already exists) is one `error:` line on standard error and exit 1, never a traceback. A `--config` that is missing or not valid TOML is named. Set `DF_DEBUG=1` to see the traceback. The long-running services (`manager`, the workers, `sensor`, `canary-*`) keep their tracebacks. A failed `enroll` or `rotate` leaves no key file behind.
- `deceptionfield --help` describes every command, and `--help` after a command describes that command.
- The `manager` container mounts `manager/` read-only at `/config` and runs as uid 10001. A command that writes a file (`--out`) needs a writable directory mounted into the container. The installer does this for the sensor key with `-v "$DF_HOME/sensor:/sensor"`. The examples below that mount `out/` follow the same pattern.
- Commands that print to standard output can be redirected on the host. Add `-T` to `run` when you redirect, as the installer does.

## First run and setup

| Command | Purpose | Example |
|---|---|---|
| `init BASE [--host HOST]... [--first-run] [--fetch] [--ssh] [--capture research\|standard] [--public-url URL] [--secure-cookies]` | Create the directory layout, configuration and secrets under `BASE`. `--first-run` creates no `operator.pass`: the first administrator is made with a setup code. `--fetch` turns payload fetching on, `--ssh` points the sensor at Cowrie and its log, `--capture standard` writes the organization's capture level. `--public-url` writes the public entry point's address (add its host with `--host`); `--secure-cookies` sends sign-in cookies over HTTPS only. Needs no `--config` | Run by the installer: `docker run --rm -v "$DF_HOME:/data" IMAGE init /data --first-run` |
| `migrate` | Apply database migrations | `dfctl migrate` |
| `setup [--sample FILE] [--sensor-key-out FILE] [--first-run]` | Migrate and seed a first site and sensor from a sample workspace. `--first-run` creates no `operator` user. For new installs only: never run it on a production database | Run by the installer |
| `setup-code` | Print a one-time code for creating the first administrator. Valid 24 hours, replaces any earlier code, refused once an organization administrator exists or setup is complete | `dfctl setup-code` |
| `mfa-reset USERNAME` | Clear an account's second factors and recovery codes and end its sessions; its next sign-in sets a new factor. Audited as `mfa.reset`. For a locked-out administrator | `dfctl mfa-reset alice` |
| `check` | Run the framework's system checks, then check the deployment: unapplied migrations, `destination_profiles` that do not validate, `*_file` secrets and file settings that cannot be read or are empty, and NDJSON folders that do not exist. Each problem is one `problem:` line naming the setting (never its value); the exit code is 1 if there are any | `dfctl check` |
| `demo` | Fill a fresh install with two demo clients whose hits raise every rule. Refused once the database holds clients or observations | `dfctl demo`, or `DF_DEMO=1` at install |

## Clients, sites and access

| Command | Purpose | Example |
|---|---|---|
| `org mode single\|mssp` | Switch the organization's mode | `dfctl org mode mssp` |
| `client create SLUG --name NAME` | Create a client. The name cannot be blank | `dfctl client create acme --name "Acme Ltd"` |
| `client list [--json]` | List clients: slug, name, archived or active, site count | `dfctl client list` |
| `client archive SLUG` | Archive a client: its sites grant nothing and its sensors are refused | `dfctl client archive acme` |
| `client unarchive SLUG` | Restore an archived client | `dfctl client unarchive acme` |
| `client quota SLUG N` | Set a client's retained-observation quota, all its sites together (N is at least 1) | `dfctl client quota acme 2000000` |
| `site create CLIENT SITE` | Create a site under a client | `dfctl site create acme acme-hq` |
| `grant USER --org-role R` | Grant an organization role: `mssp_admin` or `mssp_analyst` | `dfctl grant alice --org-role mssp_admin` |
| `grant USER --client C --client-role R` | Grant a client role: `client_admin` or `client_viewer` | `dfctl grant bob --client acme --client-role client_admin` |
| `grant USER --site S --site-role R` | Grant a site role: `viewer`, `analyst`, `engineer` or `operator` | `dfctl grant carol --site acme-hq --site-role analyst` |
| `revoke-access USER (--org \| --client C \| --site S)` | Remove a tenancy grant. At least one `mssp_admin` must always remain | `dfctl revoke-access bob --client acme` |
| `user USERNAME SITE ROLE` | Create a user with a site role (`viewer`, `analyst`, `engineer`, `operator`). The password comes from `DF_NEW_PASSWORD` or a prompt. The user adds a second factor at their first sign-in | `dfctl user dave acme-hq viewer` (interactive prompt), or pass `-e DF_NEW_PASSWORD` to `run` |
| `passwd USERNAME` | Set an account's password (from `DF_NEW_PASSWORD` or a prompt) and end all its sessions. Its second factor stays | `dfctl passwd alice` |
| `quota SITE MAX_OBSERVATIONS` | Set a site's observation ceiling (a positive number) | `dfctl quota acme-hq 500000` |
| `site keep SITE DAYS` | Drop a site's hits older than 1 to 3650 days, from now on; `all` keeps them until the site is full | `dfctl site keep acme-hq 90` |
| `enroll-token CLIENT SITE --out FILE [--fleet N] [--days D] [--starts-with plan\|nothing\|FILE] [--group G]` | Make an enrolment token for agents. It goes to a new file only its owner can read, or, with `--out -`, to standard output | `dfctl enroll-token acme acme-hq --out - > agent.token` |
| `retention SITE DAYS [--execute]` | Preview retention for a site; with `--execute`, run it. `DAYS` is 1 to 36500 | `dfctl retention acme-hq 90` |

`revoke-access` removes a tenancy grant. The plain `revoke NAME` below is unrelated: it acts on a sensor's credential.

In MSSP mode, create each site under its client before you enrol into it. `enroll` and `user` create a missing site under client `default` only in single mode; otherwise they stop with "Unknown site; run `site create CLIENT SITE` first".

## Sensors and placements

| Command | Purpose | Example |
|---|---|---|
| `enroll NAME SITE [--group GROUP] --out FILE` | Enrol a sensor and write its key to a new file | `docker compose ... run --rm -v "$DF_HOME/out:/out" manager --config /config/manager.toml enroll acme-hq-web1 acme-hq --out /out/acme-hq-web1.key` |
| `rotate NAME --out FILE` | Replace a sensor's key and write the new one to a new file | As `enroll`, with `rotate acme-hq-web1 --out /out/acme-hq-web1.key` |
| `revoke NAME` | Replace a sensor's credential with one nobody holds, so its next request is refused. It does not retire the sensor | `dfctl revoke acme-hq-web1` |
| `retire NAME` | Retire a sensor: the manager sends it a null manifest and it stops serving | `dfctl retire acme-hq-web1` |
| `sensors list [--client C] [--json]` | One line per sensor and agent: name, client, site, group, state, mode, last report, version | `dfctl sensors list --client acme` |
| `reset NAME` | Request a reset of a sensor (raises its generation) | `dfctl reset acme-hq-web1` |
| `rollback NAME REVISION` | Point a sensor back at an earlier placement revision | `dfctl rollback acme-hq-web1 12` |
| `status NAME` | Print a sensor's desired revision, retired flag, generation, last report time and last report as JSON | `dfctl status acme-hq-web1` |
| `validate FILE` | Check a workspace (manifest) file | See the note below |
| `plan FILE` | Show what applying the file would change, or "No changes" | See the note below |
| `apply FILE` | Apply the file to its sensor as a new revision | See the note below |
| `stage GROUP FILE` | Apply a manifest to every active sensor of a group in the manifest's site | See the note below |
| `compare-scenarios FILE SCENARIOS [--json]` | Preview a manifest against scenarios without applying it | See the note below |
| `test-exceptions FILE [--cases FILE] [--json]` | Preview how a manifest's exceptions behave without applying it | See the note below |

The commands that read a file need that file inside the container. Mount its directory read-only, for example:

```sh
docker compose --project-directory "$HOME/deceptionfield" \
  run --rm -v "$PWD:/work:ro" manager --config /config/manager.toml validate /work/workspace.yaml
```

The container runs as uid 10001, so the file must be readable by that user.

## Services

These are the commands the Compose services run. You do not normally run them by hand.

| Command | Purpose | Compose service |
|---|---|---|
| `manager [--bind ADDR] [--port PORT]` | Serve the manager. Defaults: `127.0.0.1`, port 18720 | `manager` (runs with `--bind 0.0.0.0`) |
| `sensor` | Serve the sensor. `--config` names `sensor.toml` | `sensor` |
| `worker [--once]` | Deliver records and notices, render scheduled reports, measure usage. `--once` runs one pass, the per-minute work (scheduled reports, metering) included, and exits | `worker` |
| `intel-worker [--once]` | Build and send STIX bundles over TAXII | `intel-worker` (profile `intelligence`) |
| `ai-worker [--once]` | Generate incident summaries and render reports with a narrative. On Compose it also writes decoy replies for the manager, through its relay on the internal `ai` network (not with `--once`) | `ai-worker` (profile `ai`) |
| `cloud-worker [--once]` | Poll the `[cloud.*]` connectors for uses of honey credentials | `cloud-worker` (profile `cloud`) |
| `enrich-worker [--once]` | Download open GeoIP, network and blocklist data into `[enrich] data_dir` and profile every source address locally | `enrich-worker` (always on) |
| `fetch-worker [--once]` | Fetch the payloads research sessions asked for, through `[fetch] egress` (Tor by default), and purge samples after retention | `fetch-worker` (profile `fetch`) |
| `canary-smtp [--bind HOST:PORT]` | Receive mail for email tokens under `DF_CANARY_DNS_ZONE`; keeps the sender and subject, never a body. Default bind: `0.0.0.0:2525` | `canary-smtp` (profile `email`) |
| `canary-dns [--bind HOST:PORT]` | Answer DNS canary tokens for `DF_CANARY_DNS_ZONE` over UDP. Default bind: `DF_CANARY_DNS_BIND`, else `0.0.0.0:53` | `canary-dns` (profile `dns`, runs with `--bind 0.0.0.0:5353`) |

The `backup` service is not a `deceptionfield` command: it runs `backup.sh` on the PostgreSQL image. `docker compose run --rm backup now` takes one backup at once, and `docker compose run --rm backup restore FILE` restores one; see [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#scheduled-backups). The `caddy`, `tunnel` and `tor` services run their own images.

## Reports, usage and export checks

| Command | Purpose | Example |
|---|---|---|
| `report --client SLUG --month YYYY-MM [--out FILE]` | Render one client's report for a finished month now, as a PDF, without an AI narrative. Stores nothing. Default file: `<client>-<YYYY-MM>.pdf` in the current directory | `docker compose ... run --rm -v "$DF_HOME/out:/out" manager --config /config/manager.toml report --client acme --month 2026-11 --out /out/acme-2026-11.pdf` |
| `usage export --from YYYY-MM --to YYYY-MM [--client SLUG] [--out FILE]` | Each client's usage per month as CSV, archived clients included. Writes to standard output without `--out` | `dfctl usage export --from 2026-11 --to 2026-12 > usage.csv` (add `-T` to `run`) |
| `research export [--client SLUG] [--since YYYY-MM-DD] [--format jsonl\|csv] [--passwords] [--out FILE]` | What decoys captured, one row per sign-in or session. `--format` defaults to `jsonl`. `--passwords` adds decrypted cleartexts (MSSP admins' call: the file is written mode 600) | `docker compose ... run --rm -v "$DF_HOME/out:/out" manager --config /config/manager.toml research export --client acme --since 2026-12-01 --format csv --out /out/research.csv` |
| `verify DESTINATION SENSOR EVENT_UUID` | Check that an event arrived at an Elasticsearch destination. Prints "Found at destination", or "Search did not find this event" and exits 2 | `dfctl verify siem acme-hq-web1 EVENT_UUID` |

## MCP bridge

| Command | Purpose | Example |
|---|---|---|
| `mcp-stdio --url URL --token-file FILE` | Bridge MCP over stdio to a manager's `/mcp` endpoint. A client of the manager: it needs no `--config` and runs on the machine of the AI client | `deceptionfield mcp-stdio --url https://df.example.com --token-file ~/.config/deceptionfield/token` |

See [API and MCP](API-and-MCP).

## Custom detections

| Command | Purpose |
|---|---|
| `detections validate DIR` | Check every `*.yaml` detection in `DIR`; exits non-zero with each mistake and its line. A file that is not UTF-8 is that file's mistake; the others are still checked. Needs no database and no `--config`: run it in CI |
| `detections sync DIR [--prune]` | Load the detections in `DIR` as file-managed (read-only in the console); `--prune` removes file-managed ones no longer in `DIR` |
| `detections export DIR` | Write every detection to `DIR` as YAML |

See [Detections and Playbooks](Detections-and-Playbooks).

## Legacy and maintenance

| Command | Purpose |
|---|---|
| `legacy-import COPY SITE SOURCE_ID` | Import the documented event subset from an offline SQLite copy of an older product's database into a site, under a retired `legacy-` sensor. Prints a JSON result |
| `issue-token --out FILE` | Write a new random token to a new file and print its SHA-256 digest as `token_digest:` |

## Release verification

A separate command, installed with the package:

```sh
deceptionfield-verify-update DIR --trusted-key keys/release.pub --version X
```

`DIR` holds the downloaded release files and `X` is the package version. It checks the Ed25519 signature over `SHA256SUMS`, then every file against it, without installing anything.

## The agent's commands

The agent is its own binary, `deceptionfield-agent`, on each endpoint.

| Command | Purpose |
|---|---|
| `deceptionfield-agent enroll --manager URL --token TOKEN [--dir DIR] [--bind ADDR] [--ca-file PEM] [--force]` | Enrol with the manager. Prefer `DF_ENROLL_TOKEN` in the environment to `--token` |
| `deceptionfield-agent run [--dir DIR]` | Run the agent. It updates itself from its manager unless updates are off; see [Deploying Agents and Sensors](Deploying-Agents-and-Sensors#automatic-updates) |
| `deceptionfield-agent version` | Print the version |
| `deceptionfield-agent capture check` | Print the packet capture backend this host offers, as JSON; exit 1 when none is available. See [Packet Capture](Packet-Capture) |
| `deceptionfield-agent decoys [--bind ADDR]` | Serve protocol decoys from plans read on standard input. The Docker sensor runs this from its image; you do not run it by hand |
| `deceptionfield-agent service install [--dir DIR]` | Windows and Linux: register or update the service. On Linux also `--profiles` and `--unconfined` |
| `deceptionfield-agent service start` / `stop` / `uninstall` | Windows and Linux: start, stop or remove the service |

See [Deploying Agents and Sensors](Deploying-Agents-and-Sensors).

## See also

- [Operations Runbook](Operations-Runbook)
- [Configuration Reference](Configuration-Reference)
- [Organization, Clients and Sites](Organization-Clients-and-Sites)
- Repository docs: [configuration.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/configuration.md), [architecture.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/architecture.md), [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md)
