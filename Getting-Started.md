# Getting Started

This page takes you from an empty Linux host to a first detection: install, create the first administrator with the setup code, run the setup wizard, onboard a first client and trip a decoy.

## Before you start

You need:

- Linux with Docker Engine and the Docker Compose v2 plugin.
- curl, and permission to use the Docker daemon.
- Free local ports 19720 (manager) and 19721 (sensor), or others you choose.

## 1. Install

```sh
curl -fsSL https://raw.githubusercontent.com/ahmadjehad2000/deceptionfield/v0.2.3/install.sh | sh
```

The URL names the release tag, so the script, the Compose files it downloads and the image it pulls (`ghcr.io/ahmadjehad2000/deceptionfield:0.2.3`, linux/amd64 and linux/arm64) are all the same version. Nothing is built on your host. The image carries the agent for Windows, Linux and macOS, so the manager hands out agents by itself. The [releases page](https://github.com/ahmadjehad2000/deceptionfield/releases) names the latest release.

**The signature check.** The image is signed by the repository's release workflow. When [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) is installed, the installer checks the signature of the exact digest it pulled and installs nothing if the check fails. Without cosign it goes on and prints a line starting `NOT VERIFIED`. To refuse an unverified install, pipe to `DF_VERIFY=1 sh` instead of `sh`.

To read the installer before running it, download it first: `curl -fsSL -o install.sh <the URL above>`, read it, then `sh install.sh`.

### Or build from a checkout

To run exactly the source you have read, or a change of your own:

```sh
git clone https://github.com/ahmadjehad2000/deceptionfield.git
cd deceptionfield
docker build -t deceptionfield:dev .
DF_IMAGE=deceptionfield DF_VERSION=dev ./install.sh
```

Run from a checkout, the installer copies the Compose files from `deploy/` and downloads nothing. An image you built has no signature, so none is checked.

What the installer does:

1. Checks Docker, Compose v2, the Docker daemon and curl, and that the two ports are free. Outside a checkout it downloads the Compose files for the release, pulls the image and checks its signature.
2. Creates `$DF_HOME` (default `~/deceptionfield`) with `.env`, `compose.yaml`, `manager/` (configuration and secrets), `sensor/` and `out/`.
3. Runs `init --first-run`, then `setup --first-run`, which migrates the database and creates a first site and a sensor from a sample workspace. It creates no user and no password file.
4. Starts PostgreSQL, the manager, the worker, the sensor and an nginx ingress, bound to `127.0.0.1` only.
5. Waits up to 120 seconds for the manager, issues a setup code, and writes `$DF_HOME/.installed` last.

Running the installer again never changes a finished install, and resumes an unfinished one.

Options are environment variables set before you run it:

| Variable | Default | Meaning |
|---|---|---|
| `DF_VERSION` | the installer's own release | Image tag and release to install. Use `dev` with the image you built |
| `DF_IMAGE` | `ghcr.io/ahmadjehad2000/deceptionfield` | Image repository. Use `deceptionfield` with the image you built |
| `DF_VERIFY` | `auto` | Signature check of the published image: `auto` checks when cosign is installed, `1` refuses to install without the check, `0` never checks |
| `DF_REF` | `v$DF_VERSION` | Git ref the Compose files are downloaded from |
| `DF_DEPLOY_URL` | the repository at `DF_REF` | Where the Compose files are downloaded from; set it to a mirror of `deploy/` on a network that cannot reach GitHub |
| `DF_HOME` | `$HOME/deceptionfield` | Install directory |
| `DF_MANAGER_PORT` | `19720` | Host port for the manager |
| `DF_SENSOR_PORT` | `19721` | Host port for the sensor |
| `COMPOSE_PROJECT_NAME` | `deceptionfield` | Compose project name, saved in `.env` and used for the containers and the database volume |

The result is saved in `$DF_HOME/.env`. See [Configuration Reference](Configuration-Reference).

## 2. The setup code

When the installer finishes it prints:

```
Open http://127.0.0.1:19720/app/setup and enter this setup code: <code>
```

- The code is valid for 24 hours and works once.
- Only its SHA-256 digest is stored. A new code replaces any earlier one.
- Running the installer again on a finished install never prints a code. It prints the command that issues a new one:

```sh
docker compose --project-directory "$HOME/deceptionfield" -f "$HOME/deceptionfield/compose.yaml" \
  run --rm manager --config /config/manager.toml setup-code
```

The command refuses once an organization administrator exists or setup is complete.

## 3. The setup wizard

Open `/app/setup`. The wizard is shown once and has five steps.

| Step | What you enter |
|---|---|
| **Administrator** | The setup code, a username and a password of 12 to 128 characters. This creates the first organization administrator and signs you in |
| **Mode** | Single organization, or MSSP (several clients). Single mode changes the wording, for example Set up protection instead of Add client. Single sign-on is shown as configured or not; it is set in `manager.toml` |
| **Brand** | A display name, primary and accent colours as `#rrggbb`, and an optional PNG logo |
| **Alerts** | Email, Slack, Teams or webhook with a target, or none. This records your preferred channel. Notices are sent by destinations, see [Notifications and Integrations](Notifications-and-Integrations) |
| **Finish** | Completes setup, then goes to the first client wizard or to the dashboard |

If an administrator already exists but setup is unfinished, the wizard asks you to sign in and continues from the first step the server has not stored yet.

After setup, the console is at `/app/`. Signing in happens on the manager's own page at `/login/`. Signing in at `/login/` directly lands on the older overview at `/home/`; go to `/app/` for the console.

## 4. Onboard a first client

The onboarding wizard is at `/app/clients/new` (organization administrators only) and can be resumed at `/app/clients/SLUG/onboard`.

| Step | What happens |
|---|---|
| **Profile** | Name, slug (fixed once created), industry, size and the environment surfaces |
| **Plan** | A suggested set of decoy documents for the industry, grouped as restricted and public. Edit titles and text, remove items, or use **Add decoy file** for a file placed on hosts that run the agent. Saving a plan deploys nothing |
| **Kit** | Choose how to deploy: **Agent** (recommended), **Deploy with your RMM**, or **Docker sensor**. See [Deploying Agents and Sensors](Deploying-Agents-and-Sensors) |
| **Trip test** | Request the shown try path on port 18721 of the sensor host. The page checks every 3 seconds for an observation received since the test started. You can skip it |
| **Done** | A summary with the share of surfaces supported (or Not deployed) and a link to the client |

Either secret generated in the Kit step (the enrolment token or the sensor key) is shown once and held only in memory for that visit.

The client page shows a Continue setup link while the client has no live sensor.

## 5. See a first detection

The installer's sample workspace already places a decoy on the bundled sensor. Open:

```
http://127.0.0.1:19721/build-inventory
```

The request appears as an observation in the console. For a client you onboarded yourself, the Trip test step does the same thing against that client's own sensor or agent.

When a decoy placed for a restricted audience is retrieved, the manager raises a finding and groups it into an incident. Open Incidents in the header to see it, with its playbook explanation. See [Incidents and Response](Incidents-and-Response).

## 6. Before you expose it

The default install listens on `127.0.0.1` only. To reach the manager from other machines:

1. Put your own TLS reverse proxy in front of the manager port.
2. In `manager/manager.toml` set `secure_cookies = true` and list the public host name in `hosts`.
3. Set `public_url` so that deployment kits, install commands and notice links carry the right address.
4. Restart the manager and the worker.

Files under `manager/`, `sensor/` and `out/` belong to the container user (uid 10001), mode 0700 and 0600. Edit them with `sudo` or through a root container; [Operations Runbook](Operations-Runbook) has the commands.

## Next steps

- Add destinations so that incidents reach people: [Notifications and Integrations](Notifications-and-Integrations).
- Invite colleagues and client contacts: [Organization, Clients and Sites](Organization-Clients-and-Sites).
- Plant canary tokens where no agent can go: [Decoys and Canary Tokens](Decoys-and-Canary-Tokens).

## See also

- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
- [Configuration Reference](Configuration-Reference)
- [Operations Runbook](Operations-Runbook)
- [Troubleshooting](Troubleshooting)
- Repository docs: [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md)
