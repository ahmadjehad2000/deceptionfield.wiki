# Cloud and Identity Tripwires

This page covers honey credentials and honey accounts: an AWS access key, an Azure application, a GCP service account, an Entra user and an Active Directory user. It says what to create at the provider, how to keep it powerless, and how the manager learns that it was used.

## How they work

A tripwire has two parts, set up separately:

- **A token**, created in the Canary tokens section of the client page (groups **Cloud** and **Identity**) or with the API. It names the honey credential by its `match` and holds what to plant.
- **A way for hits to arrive.** For AWS, Azure, GCP and Entra that is a **connector**: read-only credentials for one client's provider account, added by an MSSP admin in **Settings, Cloud connectors** (or as a `[cloud.<name>]` block in `manager.toml`), polled once a minute by the `cloud-worker` service. For Active Directory it is a **forwarder** on each domain controller that posts signed events to the manager.

| Kind | `match` | Hits arrive through | Rule |
|---|---|---|---|
| `aws_key` | The access key id | An AWS connector (CloudTrail) | `cloud-key-used` (critical) |
| `azure_app` | The application (client) id | An Azure connector (sign-in log) | `cloud-key-used` (critical) |
| `gcp_key` | The service-account email | A GCP connector (audit log) | `cloud-key-used` (critical) |
| `entra_user` | The user principal name | An Azure connector (sign-in log) | `honey-identity-signin` (high) |
| `ad_user` | The account as `DOMAIN\name` | A forwarder on each domain controller | `honey-identity-signin` (high), and `kerberoast-lure` (high) for event 4769 |

A `match` is compared without regard to case and can belong to one token only on the whole manager.

The manager never creates, changes or disables anything at the provider. You create the honey principal yourself, and remediation stays with you.

## The honey secret is bait

A token stores the honey credential's secret (the AWS secret access key, an application's client secret, a service account's key file, a honey user's password) and shows it to client admins in the console and the API. That is deliberate: it is the thing you plant. It is labelled as bait wherever it is shown.

**It must open nothing.** The principal behind it has no permissions, no roles, no group memberships. Never give a token a credential that can do anything.

The connector's own credentials are the opposite case. Typed into the console they are stored encrypted and never shown again; in `manager.toml` they are files, read at each poll. Either way they are sent only to the provider, and never stored in clear, logged, audited or returned by the API.

**Place the key on agents.** With the secret given, **What to plant** on the token's row offers **Place on agents**: the key file goes on the agents you choose, in public documents or in their shared folder, and opening it raises a finding before anyone uses the key. Disabling the token takes the file away.

## AWS access key

**Create the honey key.** A user with no policy at all, and one access key:

```sh
aws iam create-user --user-name svc-backup-legacy
aws iam create-access-key --user-name svc-backup-legacy
```

Attach no policy and add the user to no group. Create the token with the key id as `match` and the secret as `secret` (required for `aws_key`), then plant the lure the token shows, for example in a repository, a CI variable or a laptop's `~/.aws/credentials`.

**Give the connector a reader.** A separate IAM user (or role credentials) with only this policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {"Effect": "Allow", "Action": "cloudtrail:LookupEvents", "Resource": "*"}
  ]
}
```

```toml
[cloud.acme-aws]
type = "aws"
client = "acme"
access_key_id = "AKIAIOSFODNN7EXAMPLE"
secret_access_key_file = "secrets/acme-aws-reader"
regions = ["us-east-1", "eu-west-1"]
```

- List every region the account uses, and always `us-east-1`: the global services log there. Keep the list to the regions that matter.
- `url` replaces the CloudTrail address for a VPC endpoint. An endpoint serves one region, so a block with `url` and more than one region is `Config invalid`: write one block per region.

**What to expect.** CloudTrail's event history is on in every account; no trail needs creating. CloudTrail delivers events some minutes after the call, typically 5 to 15, and the finding appears on the first poll after the event does. `sts:GetCallerIdentity`, the first thing most intruders run with a found key, always succeeds and is always recorded. A hit records the event name, the service, the region, the caller's address and user agent as CloudTrail wrote them, and the error code if the call was refused. Calls inside one minute fold into one hit.

## Azure application

A token of kind `azure_app` names an app registration by its application (client) id. `tenant` and the bait client `secret` are optional and only make the lure complete.

```sh
az ad app create --display-name svc-backup-legacy
az ad sp create --id <application id>
az ad app credential reset --id <application id>
```

Grant it nothing.

**The connector** is a second app registration with the application permission `AuditLog.Read.All` on Microsoft Graph (admin consent granted) and nothing else. Reading sign-in logs through Graph needs a Microsoft Entra ID P1 or P2 licence on the tenant.

```toml
[cloud.acme-entra]
type = "azure"
client = "acme"
tenant = "00000000-0000-0000-0000-000000000000"
client_id = "11111111-1111-1111-1111-111111111111"
client_secret_file = "secrets/acme-entra-reader"
```

`url` and `auth_url` replace `https://graph.microsoft.com` and `https://login.microsoftonline.com` for a national cloud. The same connector reads sign-ins of honey Entra users.

## GCP service account

A token of kind `gcp_key` names a service account by its email. Create it with no role, and a key for the lure:

```sh
gcloud iam service-accounts create svc-backup-legacy --project <project>
gcloud iam service-accounts keys create bait.json --iam-account <the account's email>
```

**The connector** is another service account with `roles/logging.privateLogViewer` on the project, and its JSON key in a file. Turn on Data Access audit logs for the services an intruder would try (at least Cloud Storage, IAM and Resource Manager), or a refused call leaves no entry to find.

```toml
[cloud.acme-gcp]
type = "gcp"
client = "acme"
project = "acme-prod-1"
service_account_file = "secrets/acme-gcp-reader.json"
```

Where policy forbids key files and the manager runs on Google Cloud, use `identity = "metadata"` in place of `service_account_file`: the connector then uses the machine's own service account. That is the manager's identity, so give the account that one role; only an MSSP admin can set it. See [Without a key file](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/cloud-tripwires.md#gcp).

## Bait secret and bait bucket

On Google Cloud, from 0.2.5. An intruder who already has an account that works doesn't need your honey key: they read your secrets and buckets. Create a token of kind *Bait secret* (`project-id/secret-name`) or *Bait bucket*, then the bait itself with the command under **What to plant**. Any read raises `cloud-bait-read` (critical), and the evidence names the account that did it.

- **Google logs reads only when you turn that on**: *IAM & Admin, Audit Logs*, **Data Read** for Secret Manager and Cloud Storage.
- Up to 10 accounts may be named that read everything, such as a scanner. Their reads are kept without an alert.
- Google may leave the caller out of a refused read, and never logs reads of a public bucket.
- It was tested against a stand-in for Google's log, not yet on Google Cloud. Read the bait once yourself to be sure.

See [the documentation](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/cloud-tripwires.md#a-bait-secret-and-a-bait-bucket).

## Entra user

Create a cloud-only user with a plausible name, no licence, no roles and no group memberships. Give it a long random password, or a password you then plant as bait: pass it as the token's `secret` and the lure shows the pair.

Keep the account out of every group and application, and consider a Conditional Access policy that blocks it outright. A blocked sign-in is still logged and still a hit.

Hits are read by an Azure connector (above). Entra writes a sign-in to the log a few minutes after it happens. A hit records the application and client the sign-in used, the address Entra saw and the error code of a failed attempt.

## Active Directory user

An `ad_user` token comes with a kit of two PowerShell scripts, filled in for the token. The token's row in the console offers them to download.

| Script | Run | What it does |
|---|---|---|
| `deceptionfield-ad-honey-account.ps1` | Once, as a domain administrator, on a domain controller or a host with the ActiveDirectory module | Creates the user with a 68-character random password that is never shown or stored, sets a service principal name on it (default `MSSQLSvc/sql-archive01:1433`), and adds an audit rule for reads of the object. Run again, it changes nothing that is already there. It touches no other object |
| `deceptionfield-ad-forwarder-install.ps1` | As an administrator, on every domain controller | Writes the forwarder under `%ProgramData%\Deceptionfield\ad-forwarder` (readable by SYSTEM and Administrators only) and registers the scheduled task `Deceptionfield AD Forwarder`, which runs every minute as SYSTEM |

Leave the account out of every group. The forwarder script holds the token's signing key: store it as you would the key. Somebody who has the key can raise false hits on that one token and nothing more.

The forwarder reads the Security log from where it last stopped and posts each of these events that names the honey account:

| Event | Meaning |
|---|---|
| 4768 | A Kerberos ticket-granting ticket was requested |
| 4769 | A Kerberos service ticket was requested for the account's service principal name (`kerberoast-lure`) |
| 4771 | Kerberos pre-authentication failed |
| 4625 | A logon failed |
| 4776 | NTLM credential validation was attempted |

The domain controllers must audit these: "Audit Kerberos Authentication Service", "Audit Kerberos Service Ticket Operations", "Audit Credential Validation" and "Audit Logon", success and failure, in the Default Domain Controllers Policy's advanced audit settings.

A post that fails stops the run, and the next run starts from the same event, so an outage delays events and loses none while the Security log still holds them. On its first run the forwarder starts from the newest event and does not replay the log.

The forwarder posts to `POST /t/<ident>/event` on the manager, signed with HMAC-SHA256 over a timestamp and the body. A missing or wrong signature, or a timestamp more than 300 seconds from the manager's clock, gets the same 404 an unknown canary URL gets. An event the token has already counted answers 204 and records nothing, so a forwarder can always retry.

Confirm a forwarder end to end by requesting a ticket for the honey account's service principal name and waiting for the finding.

## Connectors and the cloud-worker

An MSSP admin adds connectors in **Settings, Cloud connectors**, from a form for each type; or the host administrator writes `[cloud.<name>]` blocks in `manager.toml`, which then lock that section in the console. The examples on this page use the file form; the fields are the same in the console, where a `*_file` field takes the credential itself. See [Configuration Reference](Configuration-Reference) for the fields. Connectors are polled by their own service so that a slow provider never delays alert delivery. Start it once the first connector exists:

```sh
docker compose --project-directory "$DF_HOME" --profile cloud up -d cloud-worker
```

Without it no connector is polled and every connector stays at Not polled yet. With no block configured it makes no outbound call.

A connector belongs to one client and only ever asks for, and counts, that client's active tokens. Every poll reads the last 15 minutes again, to catch events the provider delivered late; an event is counted once by its provider event id. A failed poll loses nothing: the next poll reads the same window again.

### Connector states

The client page lists the client's connectors to organization roles and client admins: name, type, state, the reason of a failing one and when it was last checked.

| State | Console wording | Meaning |
|---|---|---|
| `new` | Not polled yet | Configured; not polled yet. Staying here usually means that no `cloud-worker` is running |
| `ok` | OK | The last poll read the log |
| `failing` | Failing | The last poll failed; the reason says how |
| `disabled` | Disabled | Removed from the configuration, switched off, or its client is archived |

### Failing reasons

| Reason | What to check |
|---|---|
| `Config invalid` | The block does not validate, or its `client` or `type` changed. The cloud worker's log names the field |
| `Credentials unreadable` | The credential file is missing, empty or not a key |
| `Destination address refused` | The provider address resolves to an address the outbound guard refuses |
| `Access refused` | The provider refused the credentials or they lack the permission above |
| `Provider unavailable` | A timeout, a 429 or a 5xx; it will be tried again in a minute |
| `Request rejected` | The provider refused the request itself |
| `Provider answer malformed` | The answer was not in the provider's documented shape |
| `Poll time spent` | The poll ran past its 20 seconds |

The reason is always one of these sentences, never the provider's own text. A connector that stays `failing` for more than seven days starts again from seven days back.

A connector's name never moves to another client: change `client` or `type` under the same name and it fails with `Config invalid` until you give it a new name.

## Coverage

| Surface | `protected` | `degraded` | `unprotected` |
|---|---|---|---|
| `cloud` | An active token whose connector is `ok` | Tokens, but no working connector for any of them | No token |
| `identity` | An active AD account token, or an active Entra user token whose Azure connector is `ok` | Only Entra tokens and no working connector | No token |

The surface appears on the coverage map when the client's profile names a cloud or a directory, or the client has such a token. The token form warns when no connector of the client reads that kind.

## Confirm a new tripwire

After you set up a connector, make a harmless call with the honey credential (for AWS, `aws sts get-caller-identity`) and wait for the finding. For Active Directory, roll the scripts out through a lab or pilot domain controller first, as you would any change to a domain controller, then request a ticket for the honey account and wait for the finding.

## See also

- [Decoys and Canary Tokens](Decoys-and-Canary-Tokens)
- [Incidents and Response](Incidents-and-Response)
- [Configuration Reference](Configuration-Reference)
- [Troubleshooting](Troubleshooting)
- Repository docs: [cloud-tripwires.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/cloud-tripwires.md), [identity-tripwires.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/identity-tripwires.md)
