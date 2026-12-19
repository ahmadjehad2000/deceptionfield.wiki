# Troubleshooting

This page lists symptoms with their cause and fix, built from the failure reasons and states the product reports: installer messages, sign-in and setup, agents and sensors, decoys, canary tokens, cloud connectors, deliveries, reports and AI summaries.

Reasons shown by the product are fixed sentences. Search this page for the exact text.

## Installer

| Message | Cause | Fix |
|---|---|---|
| `Docker is required: ...` | `docker` is not on the path | Install Docker Engine and run the installer again |
| `Docker Compose v2 is required: ...` | The `docker compose` plugin is missing | Install the Compose v2 plugin |
| `Cannot talk to the Docker daemon: ...` | The daemon is stopped, or your user may not use it | Start Docker, or add your user to the `docker` group |
| `curl is required to check the manager and download files.` | `curl` is missing | Install curl |
| `Port 19720 is already in use: free it or set DF_MANAGER_PORT to another port.` (or `DF_SENSOR_PORT`) | Something else listens on the port | Free it, or set the variable before running the installer |
| `Could not check $DF_HOME (docker exited N, for example the image ... could not be pulled)` | On a resumed install, the probe container failed to start, for example because the image named by `DF_IMAGE` and `DF_VERSION` is not available. Nothing was changed | Fix Docker or the image, then run the installer again with the same variables |
| `Could not pull ghcr.io/...: check the version and your network; nothing was changed.` | The host cannot reach `ghcr.io`, or `DF_VERSION` names a release that does not exist | Check the network and the version on the [releases page](https://github.com/ahmadjehad2000/deceptionfield/releases). With an image you built, pass `DF_IMAGE=deceptionfield DF_VERSION=dev` |
| `NOT VERIFIED: cosign is not installed, so the signature of ... was not checked.` | cosign is not on the path. The install goes on | Install cosign and run the installer again, or verify by hand as in the repository's `docs/install.md` |
| `DF_VERIFY=1 but cosign is not installed: ...` | You asked for a verified install and cosign is missing | Install cosign |
| `The signature of ... did NOT verify: ...` | The image pulled was not signed by the release workflow of `ahmadjehad2000/deceptionfield`. Nothing was installed | Do not install it. Check where `DF_IMAGE` points and report it if it is the published image |
| `Could not download .../compose.yaml` | The host cannot reach GitHub, or `DF_REF` names a ref that does not exist | Check the network, set `DF_DEPLOY_URL` to a mirror of `deploy/`, or run `./install.sh` from a checkout |
| `The manager did not answer at http://127.0.0.1:19720/login/ within 120 s.` | The manager did not start | `docker compose --project-directory "$DF_HOME" logs manager postgres`, fix the cause, run the installer again |
| `deceptionfield: install did not finish. ...` | A step failed | Look at the logs it names, then run the installer again: it resumes and does not redo finished steps |
| `deceptionfield is already installed in ...` | A finished install exists there. The installer never changes it | Nothing to do. To start over, remove the install; see [Operations Runbook](Operations-Runbook) |
| `Resuming an unfinished install in ...` | An earlier run stopped partway | Informational |

## Setup and sign-in

| Symptom | Cause | Fix |
|---|---|---|
| `Setup code is not valid` | The code is wrong, was used, is older than 24 hours, or was replaced by a newer one. Every refused code gives the same message | Issue a new code with `setup-code` |
| `setup-code` refuses | An organization administrator already exists, or setup is complete | Sign in as that administrator. If nobody can, grant the role on the host with `grant USER --org-role mssp_admin` |
| The installer printed no code | It was run on a finished install | Use the `setup-code` command it printed |
| After signing in you see an older overview, not the console | Signing in at `/login/` directly lands on `/home/` | Open `/app/` |
| "an administrator must finish setup" | Setup is unfinished and you are not an administrator | An organization administrator completes the wizard at `/app/setup` |
| The console shows 404s for new assets after a rebuild | The manager indexes built assets once at start | Restart the manager |
| Requests fail once the manager is behind a proxy | The public host name is not in `hosts`, or cookies are not marked secure | Add the host to `hosts`, set `secure_cookies = true`, restart the manager |
| `Username is not available` | The name is in use (in any letter case), listed for organization sign-in, or reserved | Choose another. The code or invitation stays usable |
| `Invitation is not valid` | The token is unknown, used or expired; the client is archived; or the inviter is no longer an admin of the client | Send a new invitation |
| Adding a second client is refused | The organization is in single mode | Switch to MSSP mode: `deceptionfield org mode mssp` on the host, or `PATCH /api/v1/org` |
| `Site name is not available` | Site names are unique across the whole install | Prefix the name with the client slug |

## Agents

| Symptom | Cause | Fix |
|---|---|---|
| The Agent choice in the Kit step offers no command | The manager has no agent binaries, or their `SHA256SUMS` is incomplete | Use the published image, which carries them, or build the image with the repository's Dockerfile so the agent directory is complete; or use the Docker sensor |
| `already enrolled` (exit 1 from the install command) | The host has an enrolled state directory | Nothing to do. To enrol afresh, stop the agent and use `enroll --force` |
| `Enrolment token rejected` (403) | The token is unknown, used, exhausted, revoked or expired, or the client is archived. The answer is the same for all | Issue a new token |
| `Enrolment outside contract` (422) | A malformed request, or a plan the manager cannot build for an agent. The token is left unused | Check the client's plan; retry |
| `deceptionfield-agent install: Enrolment failed (exit 1).` or `... enrolment failed; the existing install, if any, is unchanged` | An RMM script's token was exhausted, expired or revoked. The agent's own reason is on an earlier line | Generate a new script or token |
| The RMM job is marked failed with `Disable-ScheduledTask : The system cannot find the file specified` (and `Stop-ScheduledTask`) on stderr, although the agent installed | The script came from a manager older than 0.2.3. On a host with no scheduled task from an earlier agent, its `*-ScheduledTask` calls wrote errors that most RMMs treat as failure | Upgrade the manager to 0.2.3 and generate the script again. Hosts already done are fine: `Get-Service DeceptionfieldAgent` shows the service |
| The RMM script prints one line and exits 1 under 32-bit PowerShell | The script was piped to PowerShell, so it has no file to run again in 64-bit PowerShell | Run it from a file |
| The agent is enrolled but the decoys are never reached on Windows | Windows Defender Firewall blocks inbound connections to the new listener | Allow inbound TCP on the decoy ports (18721 for the default plan) for `deceptionfield-agent.exe` |
| The agent stops serving and retries every 60 seconds | The manager answered 403: the credential was revoked, or the client is archived | Intended after a revoke. Otherwise enrol again |
| The agent refuses its state directory on Windows, naming a path and an owner SID | A file or folder there is owned by another account, or is a reparse point or has more than one hard link | Remove it and enrol again. Run `enroll` and `run` as the same account |
| The Windows service starts and stops again | The agent exited | Read `agent.log` in the state directory |
| The trip test stays at waiting | No observation has arrived since the test started: the try path was not requested on port 18721 of the right host, a firewall blocks it, or the agent cannot reach the manager | Request the shown path again; check the firewall and the manager URL |
| Events are dropped and reported as loss | The spool reached 20000 events during a long manager outage, or the manager refuses events because a retention quota is full | Restore the manager; raise the quota or run retention |
| A sensor shows `stale` or `silent` | Its last report is older than 30 seconds, or older than 15 minutes | Check the host, the agent service and its route to the manager |
| A remote Docker sensor cannot connect | It connects to `public_url`, or to the address the kit was requested on. On a loopback install the kit uses `--network host`, which works only on the manager host | Set `public_url` to an address the sensor host can reach, restart the manager, generate the kit again |

## Decoys and decoy files

| State or reason | Cause | Fix |
|---|---|---|
| `location folder missing` | The `documents` folder does not exist on the host (most Linux hosts have no `/srv/share`) | Create it, or set `shared_dir` in `agent.json` |
| `name in use` | A file with the decoy's name exists and the agent did not place it. The agent never overwrites it | Rename or remove that file |
| Open watcher unavailable: `fanotify not permitted (needs root)` | The Linux agent runs without root | Run it as root. Drift detection works either way |
| Open watcher unavailable: `audit policy disabled` | On Windows the File System audit subcategory, which the agent enables for file auditing, is off and cannot be re-enabled (Group Policy) | Allow the subcategory in policy. Change, rename and deletion detection continue either way |
| No open events from a macOS host | macOS has no open detection yet. Every platform detects changes, renames and deletions | See [Roadmap](Roadmap) |
| No open events from a Windows host | The agent is older than 0.2.2, runs without SYSTEM or administrator rights, or the audit policy is off (see the row above). The opener may also be an allowlisted Microsoft scanner | Replace the agent with the current binary and run it as the service; check that the decoy's open watcher reports `watching` |
| Decoy `unknown` | Its sensor is not `healthy`, so the last report is not trusted | Fix the sensor |
| Decoy `drifted`, `absent`, `restoring` | The file was changed or removed on the host. This also raises a `decoy-drift` finding | Treat the incident; the agent restores the file |
| Decoy `failed` | A listener gave a reason, or a file could not be placed. The reason is shown | Act on the reason |
| A plan edit does not reach agents | A plan edited after placement is not pushed to agents that already have placements | By design |
| The Windows Security log fills | The agent's drift check adds about 2,880 events per decoy per day | Size the Security log accordingly |

## Canary tokens and AI-agent lures

| Symptom | Cause | Fix |
|---|---|---|
| "DNS tokens need a delegated zone"; the DNS kind is disabled | `DF_CANARY_DNS_ZONE` is unset | Set it in `.env`, recreate the manager, start `canary-dns` |
| The manager does not start after setting the zone | The zone value is not a valid hostname of at most 226 characters | Fix the value |
| `canary-dns` exits at once | No zone is set. It stops after at most 5 restarts | Set `DF_CANARY_DNS_ZONE` |
| A DNS token never records a hit | The zone is not delegated, UDP port 53 does not reach `canary-dns`, or the responder could not load the token list yet | Check with `dig +trace`; check `DF_CANARY_DNS_PUBLISH` and the firewall; read the `canary-dns` log |
| A new DNS token misses its first lookups | The token list reloads every 10 seconds | Wait 10 seconds after creating one |
| A URL token's link points at `127.0.0.1` or an internal name | Neither `DF_CANARY_BASE_URL` nor `public_url` is set, so the address the console was opened on is used | Set one of them |
| A hit's source is your proxy's address | The source is the address that connected to the manager. `X-Forwarded-For` is kept as evidence | Read the forwarded address in the hit's evidence |
| Several hits show as one with "+N folded" | Hits within 60 seconds of the first fold into it | By design |
| A hit says "link preview by <service>" | Someone pasted the link into that chat or mail service | The token was still read or shared |
| Hits are missing under load | The recorder's queue of 1000 was full, the hit was over the retention quota, or the process was killed with hits waiting | Read the manager log for the warning; raise the quota |
| The decoy agent card answers 404 | Neither `DF_CANARY_BASE_URL` nor `public_url` is set | Set one of them |
| `decoy-file` is refused (422) | The token is disabled, is a hidden paragraph or an agent card, the plan is full or already has the item, or no base URL is set | Fix the cause |

## Cloud connectors

| State or reason | Cause | Fix |
|---|---|---|
| Stays at Not polled yet (`new`) | No `cloud-worker` is running | `docker compose --profile cloud up -d cloud-worker` |
| `Config invalid` | The block does not validate; its `client` or `type` changed under the same name; or an AWS block has `url` and more than one region | Read the cloud worker's log, which names the field. Give a changed connector a new name |
| `Credentials unreadable` | The credential file is missing, empty or not a key | Write the file with owner uid 10001 and mode 0600 |
| `Destination address refused` | The provider address resolves to an address the outbound guard refuses | Check `url`; set `allow_private` or `allow_http` only if that is truly intended |
| `Access refused` | The provider refused the credentials or they lack the permission | Check the reader's policy or permission |
| `Provider unavailable` | A timeout, a 429 or a 5xx | It is tried again in a minute |
| `Request rejected` | The provider refused the request itself | Check the block's fields |
| `Provider answer malformed` | The answer was not in the provider's documented shape | Read the cloud worker's log |
| `Poll time spent` | The poll ran past its 20 seconds without progress | Reduce the AWS region list |
| `disabled` | Removed from the configuration, switched off with `enabled = false`, or its client is archived | |
| A finding is late | CloudTrail delivers events typically 5 to 15 minutes after the call; Entra writes sign-ins a few minutes late | Wait |
| A GCP use raises nothing | Data Access audit logs are off for that service, so a refused call leaves no entry | Turn them on |
| An AD honey account raises nothing | The forwarder is not installed on that domain controller, the audit policies are off, or the forwarder's posts are refused (signature, or a clock more than 300 seconds off) | Check the scheduled task `Deceptionfield AD Forwarder`, the audit policy and the clock |

## Deliveries and destinations

| State or reason | Cause | Fix |
|---|---|---|
| No profile is listed when adding a destination | The host configuration approves none for that scope or client | A host administrator adds a `[destination_profiles.NAME]` table and restarts the manager and the worker |
| A save is refused (422) | The options do not validate for the type, or name an endpoint, a secret or a file | Use only the type's options |
| A save is refused (409) | The name is used in another scope, or someone else saved the destination first | Choose another name, or reload and edit again |
| `Destination address refused` | The outbound guard refused the address: a private or loopback address without `allow_private`, an `http://` URL without `allow_http`, or an address that is never allowed | Fix the profile; replay |
| `Destination unavailable` | A connection failure or timeout. The delivery is `delayed` and retried | Wait, or fix the remote side |
| `HTTP 503` and other `HTTP <status>` | The destination's answer. 408, 429 and 5xx are `delayed` and retried; other statuses are `rejected`. A 3xx is a rejection: redirects are not followed | Fix the endpoint or credential in the profile; replay a rejected delivery |
| `Ticket busy` | Another worker holds that PSA ticket; this delivery is delayed | Wait |
| A PSA ticket is marked failed | A 4xx answer to the search or the create | Fix the profile or options; replay the delivery |
| A ticket note appears twice | The worker stopped after adding the note and before marking the delivery done | Expected: notes are delivered at least once. Creating, closing and reopening happen once |
| Email is rejected | The server does not offer STARTTLS, which is required | Use a server with STARTTLS |
| Chat, email and paging messages have no link | `public_url` is not set | Set it and restart the manager and the worker |
| Delivery state `failing` | A delivery was rejected in the last 24 hours, or the last test failed | Open the delivery log, fix, replay, send a test |
| Delivery state `backlog` | The oldest waiting delivery is over 5 minutes old. A replayed old notice shows this at once | Check that the worker runs and the destination answers |
| Delivery state `idle` | Nothing was ever sent to it for this client | Check routing and the filter |
| Nothing arrives at an organization destination for one client | The client's routing for that type is Client destinations only or none, or the destination's filter excludes the severity, event or client | Change routing or the filter |
| **Send test** says the test is queued | The worker did not answer within about 30 seconds | Reload; check that the worker runs |
| A test paged someone | A PagerDuty or Opsgenie test creates a real alert | Expected; it is resolved straight after |
| A changed profile has no effect | A destination keeps the profile's values from its last save | Restart the manager and the worker, then save the destination again |
| Elasticsearch rejects records after an upgrade | A strict mapping does not allow the `ocsf` key | Allow it, then replay |

## Reports and usage

| Symptom | Cause | Fix |
|---|---|---|
| `Render failed` | The render raised an error; the cause is in the worker's log. A `report_font` path that cannot be loaded fails every report | Fix the cause, then Retry |
| `Month not finished` | The month had not ended | Request a finished month |
| A request is refused | The month has not ended, or ended before the client was added | |
| A report stays Queued | The worker is stopped. For an opted-in client, no `ai-worker` runs: the worker renders it without the narrative after 10 minutes | Start the worker |
| Names print as `?` | The built-in font draws Latin-1 only | Set `report_font` to a TrueType file and restart the worker |
| The usage section reads "No usage was measured" | The month has no usage row: metering had not started | |
| A month stays Provisional / `complete` is false | Not every day of the month is closed, or it is the client's first month | |
| No usage at all | Only the long-running worker meters. `worker --once` does not | Run the `worker` service |
| Many reports take minutes on the 1st | At most three are rendered per minute | Wait |

## AI summaries

| Reason or symptom | Cause | Fix |
|---|---|---|
| A summary stays `queued` | No `ai-worker` is running | `docker compose --profile ai up -d ai-worker` |
| No provider can be chosen | `manager.toml` has no valid `[ai.<name>]` table. An unknown field makes a profile unavailable; the worker log names it | Fix the profile; restart the manager, the worker and the `ai-worker` |
| `No AI provider is set` | The organization has not picked a provider | Pick one at `/app/settings/ai` |
| `AI is not enabled for this client` | The client's opt-in is off | Turn on AI summaries on the client page |
| `Provider is not configured` | The chosen profile is missing or invalid, or its key file is missing or empty | Fix the profile or the key file |
| `AI budget reached` | The client used its calls for the UTC day (`ai_daily_calls`, default 200) | Wait for the next UTC day, or raise the setting |
| `Provider unavailable` | The provider could not be reached, or answered 408, 429 or 5xx | Retry the summary; check that the `ai-worker` can reach the provider |
| `Provider rejected the request` | The provider answered with another error status | Check the model name and the key |
| `Provider address refused` | The outbound guard refused the address | For a provider on a private address or plain HTTP, set `allow_private` or `allow_http` in its profile |
| `Answer did not match the schema` | The answer had an extra field, an over-long string, an unknown action or a link. It is discarded and not asked for again | Retry by hand |
| `Provider declined to answer` | The provider returned a refusal instead of an answer | Retry by hand |
| `Summary failed` | Another failure; the `ai-worker` log has it | Read the log |
| A summary shows as out of date (`stale`) | The incident gained a finding or changed state | Refresh it |

## API and MCP

| Symptom | Cause | Fix |
|---|---|---|
| 401 with a token | The token is invalid, revoked or expired, or its user was deactivated or lost every grant | Create a new token |
| 404 for something that exists | You hold no grant that reaches it. A missing grant is never 403 | Get the role |
| A token cannot create a token | Token routes are session-only | Use a browser session |
| `/mcp` answers 403 | The request carries an `Origin` that is not the manager's own | Use a non-browser client, or set `public_url` |
| `/mcp` answers 429 | Over 60 requests per token per minute | Honour `Retry-After` |
| `/mcp` answers 413 | The body is over 64 KiB | |
| An MCP client cannot connect | It does not negotiate a protocol revision the server speaks | Use a client that negotiates revision `2025-11-25` or `2025-06-18` through `initialize` |
| A tool answers `Not allowed` or is missing from `tools/list` | The token's user has no role that may use it | Use an account with the role |

## Still stuck

Read the service's log (see [Operations Runbook](Operations-Runbook)). To report a bug, open an issue in the repository. For a vulnerability, see [Security Model](Security-Model).

## See also

- [Operations Runbook](Operations-Runbook)
- [Notifications and Integrations](Notifications-and-Integrations)
- [Cloud and Identity Tripwires](Cloud-and-Identity-Tripwires)
- Repository docs: [install.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/install.md), [agent.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/agent.md), [notifications.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/notifications.md), [cloud-tripwires.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/cloud-tripwires.md)
