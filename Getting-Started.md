# Getting Started

This page takes you from an empty Linux host to a first detection: install, create the first administrator with the setup code and an authenticator app, run the setup wizard, onboard a first client and trip a decoy.

## Before you start

You need:

- Linux with Docker Engine and the Docker Compose v2 plugin.
- curl, and permission to use the Docker daemon.
- Free local ports 19720 (manager) and 19721 (sensor), or others you choose. With `DF_PUBLIC_HOST`, also ports 80 and 443.
- An authenticator app (TOTP) on your phone or computer, for the first administrator's second factor.

## 1. Install

```sh
curl -fsSL https://raw.githubusercontent.com/ahmadjehad2000/deceptionfield/v0.2.4-rc.1/install.sh | sh
```

The URL names the release tag, so the script, the Compose files it downloads and the image it pulls (`ghcr.io/ahmadjehad2000/deceptionfield:0.2.4-rc.1`, linux/amd64 and linux/arm64) are all the same version. Nothing is built on your host. The image carries the agent for Windows, Linux and macOS, so the manager hands out agents by itself. 0.2.4rc1 is a release candidate (tag `v0.2.4-rc.1`); the [releases page](https://github.com/ahmadjehad2000/deceptionfield/releases) names the latest release. Read [Known issues in 0.2.4rc1](Troubleshooting#known-issues-in-024rc1) before you rely on it.

**The signature check.** The image is signed by the repository's release workflow. When [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) is installed, the installer checks the signature of the exact digest it pulled and installs nothing if the check fails. Without cosign it goes on and prints a line starting `NOT VERIFIED`. To refuse an unverified install, pipe to `DF_VERIFY=1 sh` instead of `sh`.

**Options.** Put them before `sh` (`| DF_DEMO=1 sh`). `DF_DEMO=1` adds two demo clients whose hits raise every rule, to look around before deploying anything. `DF_PROFILE=research` adds the SSH honeypot (Cowrie). `DF_CAPTURE=standard` makes every decoy keep no cleartext passwords or sessions; research capture is the default. `DF_FETCH=0` leaves payload fetching off. `DF_PUBLIC_HOST=df.example.com` runs Caddy with automatic HTTPS so that tokens and agents can reach the manager; `DF_TUNNEL=1` uses a Cloudflare Tunnel instead (see [6. Make it reachable](#6-make-it-reachable)). The full list is in [Install](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md#options).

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

1. Checks Docker, Compose v2, the Docker daemon and curl, and that the ports are free. Outside a checkout it downloads the Compose files for the release, pulls the image and checks its signature.
2. Creates `$DF_HOME` (default `~/deceptionfield`) with `.env`, `compose.yaml`, `manager/` (configuration and secrets), `sensor/`, `out/`, and the folders `samples/`, `enrich/`, `captures/` and `backups/`. It also gives Cowrie its own host name and versions (`cowrie.env`).
3. Runs `init --first-run`, then `setup --first-run`, which migrates the database and creates a first site and a sensor from a sample workspace. It creates no user and no password file. With `DF_DEMO=1` it then adds the two demo clients.
4. Starts PostgreSQL, the manager, the worker, the sensor, the enrich worker, the backup service and an nginx ingress, bound to `127.0.0.1` only, plus the services of the profiles you chose (`fetch` by default; `ssh`, `public` or `tunnel` when asked).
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
| `DF_FETCH` | `1` | `1` runs the fetch worker and its Tor client; `0` leaves payload fetching off |
| `DF_PROFILE` | `default` | `research` also runs the SSH decoy (Cowrie) with a sample plan for it |
| `DF_CAPTURE` | `research` | `standard` makes no decoy keep cleartext passwords, commands or sessions |
| `DF_DEMO` | `0` | `1` adds two demo clients whose hits raise every rule |
| `DF_PUBLIC_HOST` | empty | A DNS name: runs Caddy on ports 80 and 443 with automatic HTTPS for it |
| `DF_PUBLIC_CONSOLE` | `0` | With `DF_PUBLIC_HOST`, `1` also serves the console and sign-in pages there |
| `DF_TUNNEL`, `DF_TUNNEL_TOKEN` | `0` | `1` with a Cloudflare named tunnel's token runs `cloudflared` instead of opening ports |
| `DF_COSIGN` | `cosign` | The cosign program to use |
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

Have an authenticator app ready (any app that supports TOTP). Open `/app/setup`. The wizard is shown once and has four steps.

| Step | What you enter |
|---|---|
| **Administrator** | The setup code, a username, a password of 12 to 128 characters, and how you will use it: one organization (single mode) or an MSSP with several clients. Single mode changes the wording, for example Set up protection instead of Add client. Then scan the QR code with your authenticator app and enter its code. This creates the first organization administrator with that app as its second factor, shows ten recovery codes once, and signs you in. Keep the recovery codes somewhere safe |
| **Brand** | A display name, primary and accent colours as `#rrggbb`, and an optional PNG logo |
| **Alerts** | Email, Slack, Teams or webhook with a target, or none. This only records your preferred channel. Notices are sent by destinations, see [Notifications and Integrations](Notifications-and-Integrations) |
| **Finish** | Completes setup, then goes to the first client wizard or to the dashboard |

If an administrator already exists but setup is unfinished, the wizard asks you to sign in and continues from the first step the server has not stored yet: brand or alerts. The mode can be changed later. Single sign-on is set in **Settings, Sign-in**.

After setup, the console is at `/app/`. Signing in has two steps: your password at `/login/`, then a code from your app, a passkey or a recovery code. Everyone else you invite adds their own second factor at their first sign-in; see [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance#a-second-factor-for-everyone). Signing in lands on the console; the manager's older pages are gone, and their old addresses redirect to the console.

## 4. Onboard a first client

The onboarding wizard is at `/app/clients/new` (organization administrators only) and can be resumed at `/app/clients/SLUG/onboard`. It has four steps.

| Step | What happens |
|---|---|
| **Profile and plan** | Name, slug (fixed once created), industry, size, the environment surfaces and whether decoys may answer with a self-hosted model. Saving them opens the plan below: a suggested set of decoy documents for the industry, grouped as restricted and public. Edit titles and text, remove items, or use **Add decoy file** for a file placed on hosts that run the agent. Saving a plan deploys nothing |
| **Kit** | Choose how to deploy: **Agent** (recommended), **Deploy with your RMM**, or **Docker sensor**; or **Skip** to deploy later from the client page. See [Deploying Agents and Sensors](Deploying-Agents-and-Sensors) |
| **Trip test** | Request the shown try path on port 18721 of the sensor host. The page checks every 3 seconds for an observation received since the test started. You can skip it |
| **Done** | A summary with the share of surfaces supported (or Not deployed) and a link to the client |

Either secret generated in the Kit step (the enrolment token or the sensor key) is shown once and held only in memory for that visit.

The client page shows a Continue setup link while the client has no live sensor. Below it, **Finish setting up** lists what the client still lacks, each linked to the page that finishes it: a saved plan, a sensor or agent that reported, a planted canary token, alerts that reach someone, and a passed reachability self-test. It disappears once all are done.

Keep client slugs short: in 0.2.4rc1 a client whose slug is 50 characters long cannot get a site (see [Known issues](Troubleshooting#known-issues-in-024rc1)).

## 5. See a first detection

The installer's sample workspace already places a decoy on the bundled sensor. Open:

```
http://127.0.0.1:19721/build-inventory
```

The request appears as an observation in the console. For a client you onboarded yourself, the Trip test step does the same thing against that client's own sensor or agent.

When a decoy placed for a restricted audience is retrieved, the manager raises a finding and groups it into an incident. Open Incidents in the header to see it, with its playbook explanation. See [Incidents and Response](Incidents-and-Response).

## 6. Make it reachable

The default install listens on `127.0.0.1` only. Canary links, documents and AI-agent lures, and agents on client networks, must reach the manager at a public address, or no token ever fires. Choose one:

| Way | How | Note |
|---|---|---|
| Caddy | Install with `DF_PUBLIC_HOST=df.example.com`. Point the name at the host and open ports 80 and 443 first | Automatic HTTPS from Let's Encrypt. Serves only token paths, agent sync and agent downloads; `DF_PUBLIC_CONSOLE=1` adds the console |
| Cloudflare Tunnel | Install with `DF_TUNNEL=1 DF_TUNNEL_TOKEN=... DF_PUBLIC_HOST=df.example.com` | No open ports. Every hit passes through Cloudflare |
| Your own TLS proxy | Forward the token paths to the manager port, then set the public address, allowed host names and secure cookies in **Settings, Reachability** | |

Then run **Settings, Reachability, Run the self-test**. It checks from outside that the name resolves, the certificate is valid, a token path answers as this manager and, with a DNS zone, that a public resolver reaches it. Each failed check says what to fix.

In 0.2.4rc1, behind any of these a token hit is credited to the proxy's address, not the caller's; see [Known issues](Troubleshooting#known-issues-in-024rc1).

Files under `manager/`, `sensor/` and `out/` belong to the container user (uid 10001), mode 0700 and 0600. Most settings no longer need them: an MSSP admin sets them on **Settings**. To edit `manager.toml` anyway, use `sudo` or a root container; [Operations Runbook](Operations-Runbook) has the commands.

## Next steps

- Add destinations so that incidents reach people: [Notifications and Integrations](Notifications-and-Integrations).
- Invite colleagues and client contacts: [Organization, Clients and Sites](Organization-Clients-and-Sites).
- Plant canary tokens where no agent can go: [Decoys and Canary Tokens](Decoys-and-Canary-Tokens).
- Look at the other settings on **Settings**: [Settings, Sign-in and Maintenance](Settings-Sign-in-and-Maintenance).
- Catch lateral movement with protocol decoys and breadcrumbs: [Lateral Movement and Research](Lateral-Movement-and-Research).

## See also

- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
- [Configuration Reference](Configuration-Reference)
- [Operations Runbook](Operations-Runbook)
- [Troubleshooting](Troubleshooting)
- Repository docs: [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [console.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/console.md), [sign-in.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/sign-in.md), [reachability.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/reachability.md)
