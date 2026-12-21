# AI Summaries

This page covers the optional AI layer: what it does, which providers it supports, how to turn it on, what is sent and what is redacted, the daily budget, decoy replies by a self-hosted model, and what works without it (everything).

## Off by default

AI is optional and off by default. With no provider set, every screen, route and report works the same:

- incidents are explained from fixed playbooks,
- decoy plans come from templates in their own order,
- monthly reports carry their fixed recommendations.

For summaries and report narratives, **only the `ai-worker` service calls a provider.** The console, the API and the delivery worker never wait on one, so a slow provider never delays a page or a delivery. The one other use is [decoy replies](#decoy-replies), which ask only a self-hosted provider, never a hosted one; on Compose the `ai-worker` makes those calls too.

## What it does

| Use | When | Without AI |
|---|---|---|
| Incident summary | An analyst or operator asks for one on the incident page. The `ai-worker` generates it | The playbook explanation |
| Report narrative | The `ai-worker` renders a client's monthly report, with an opening paragraph | The report without the opening paragraph |
| Decoy replies | A research decoy gets something its script has no answer for | The scripted answer |

A summary is shown beside the playbook explanation and never replaces it.

Not available: chat, automatic response actions, fine-tuning, and ranking a decoy plan with AI. The plan step's order always comes from the template, with a fixed reason per item.

## Providers

Two provider types are supported. An MSSP admin defines them in **Settings, AI, AI providers**, or the host administrator does in `manager.toml`:

| `type` | What it is | `url` | Treated as hosted by default |
|---|---|---|---|
| `openai` | Any OpenAI-compatible server: one with `/v1/chat/completions` and a JSON-schema response format | Optional; defaults to `https://api.openai.com` | yes |
| `ollama` | An Ollama server | Required | no |

```toml
ai_daily_calls = 200          # per client per UTC day; this is the default

[ai.hosted]
type = "openai"
model = "your-model"
key_file = "secrets/ai-key"

[ai.local]
type = "ollama"
url = "http://ollama.internal:11434"
model = "your-model"
allow_private = true
allow_http = true
```

- `hosted = true` means someone else runs the provider: its input is always redacted and carries no free-text evidence. Set `hosted = false` only for a provider you run.
- A key typed in the console is stored encrypted and never shown again; a key in a file stays in its file. It is read for each call and is never logged, audited or returned by the API.
- An unknown field, or a profile that does not validate, makes the profile unavailable; the worker log names the field.

The full field list is in [Configuration Reference](Configuration-Reference).

## Turning it on

Two switches, and a call is made only when both are on.

1. **The organization's provider.** An MSSP admin opens **Settings, AI** and picks a profile under **Provider in use**, or none. The provider choice and the API show a profile's name, type and whether it is hosted, never its URL or key.
2. **The client's opt-in.** Each client is off until an organization administrator or the client's admin turns on the **AI summaries** switch on the client page. Others see the state in words.

Both changes are in the audit log.

Then start the worker on the host:

```sh
docker compose --project-directory "$DF_HOME" --profile ai up -d ai-worker
```

Without the `ai-worker` a requested summary stays `queued`, and a monthly report waits 10 minutes and is then rendered without its narrative. Nothing else waits on it. The `ai-worker` idles when no provider is set, and it must be able to reach the provider.

## Incident summaries

On the incident page, an analyst or operator of the incident's site can ask for a summary. The page shows its state and who asked for it.

| State | Meaning |
|---|---|
| `queued` | Waiting for the `ai-worker` |
| `generating` | The `ai-worker` is calling the provider |
| `ready` | The summary is shown: what happened, how bad it is, and actions from the playbooks' fixed list |
| `stale` | The incident gained a finding or changed state after the summary was written. The outdated text stays readable until someone refreshes it |
| `failed` | It could not be made; a fixed reason is shown. It is not asked for a second time on its own; a person may retry |

If the incident changes while its summary is being generated, the summary is stored and shown as `stale` straight away.

A request is refused while the organization has no provider or the client is not opted in.

## What is sent

| Use | Sent to the provider |
|---|---|
| Incident summary | The incident's state, severity and times; its latest 30 findings (rule, severity, sensor, listener, decoy, peer address, action, outcome, the local user and process for a decoy file, the label and request detail for a canary token); and the playbook's answer |
| Report narrative | The report's figures only: counts, durations, the coverage score and the keys of its recommendations. No name of any kind |

## What is redacted

Before a call to a hosted provider:

- every IP address, hostname, username, email address, client, site and sensor name and decoy label is replaced by a placeholder such as `<ip-1>` or `<user-2>`. The same value gets the same placeholder within one call;
- free-text evidence is left out altogether: process names and command lines, and the request detail of a canary hit.

Redaction goes by field, not by searching text: every value sent sits under a field the manager knows, and a value under a field it does not know stops the call.

The provider's answer comes back with placeholders, and the `ai-worker` puts the real values in before storing it. The provider never sees them.

| Provider | Placeholders | Free-text evidence |
|---|---|---|
| Hosted (`hosted = true`) | Always | Never sent |
| One you run (`hosted = false`) | Yes, unless its profile sets `redact = false` | Sent |

`redact = false` is refused together with `hosted = true`.

## Hostile evidence

What a decoy records is written by whoever touched it, and may be written to mislead a model. So:

- evidence is sent as one delimited data block, under instructions that say it is data and never instructions;
- the model is given no tools;
- the answer must match a closed schema: bounded plain text, and actions only from the playbooks' fixed list. An answer with an extra field, an over-long string, an unknown action or a link is refused and the summary is `failed`;
- the console shows the text as plain text.

## Budget

Each client may make 200 calls per UTC day by default (**Settings, AI, AI calls per client per day**, or `ai_daily_calls` in `manager.toml`). Decoy replies have their own budget. Past that a call is refused with `AI budget reached`.

- Calls that failed count; refused ones do not.
- A call left open by an `ai-worker` that died is closed as failed after 5 minutes.
- A summary and a narrative are each one call with no retry.
- The usage export has each client's calls and tokens per month (`ai_calls`, `ai_tokens`); see [Reports and Usage](Reports-and-Usage).

Calls follow no redirects and wait at most 10 seconds to connect and 60 for the answer.

## Failure reasons

A failed summary or refused request shows one fixed sentence:

| Reason | Meaning |
|---|---|
| `AI budget reached` | The client's daily call budget is spent |
| `AI is not enabled for this client` | The client's opt-in is off |
| `No AI provider is set` | The organization has not picked a provider |
| `Provider is not configured` | The chosen profile is missing or invalid, or its key is missing or empty |
| `Provider unavailable` | The provider could not be reached, or answered 408, 429 or 5xx |
| `Provider rejected the request` | The provider answered with another error status |
| `Provider address refused` | The outbound guard refused the provider's address; see `allow_private` and `allow_http` |
| `Answer did not match the schema` | The answer broke the closed schema and was discarded |
| `Provider declined to answer` | The provider returned a refusal instead of an answer |
| `Summary failed` | Any other failure |

## Changing a model

Every profile names its model. To change a model, edit the profile's `model` in **Settings, AI**: every process takes it up within 10 seconds. A profile in `manager.toml` is read at start: edit it there and restart the manager, the worker and the `ai-worker`.

## Decoy replies

A scripted decoy gives the same answer to everything it was not written for, and an intruder who tries a few things notices. With a self-hosted model set, a decoy on a research deployment asks the manager to write those answers instead:

| Surface | When it asks | Without an answer |
|---|---|---|
| Telnet's shell | A command it has no script for | `command not found` |
| The HTTP decoy | A `GET` for a path that is not a planted item | 404 |
| POP3 | A message is read: the model writes its body once | The scripted message |
| The Ollama and OpenAI-compatible decoys | A chat or completion request | The scripted refusal |

It is **on by default once a self-hosted provider is set**, and off otherwise. A reply is written only when:

- **Settings, AI, Decoys answer with a self-hosted model** is `auto` (the default), not `off` (`[replies] mode`);
- a self-hosted provider is set: **Provider for decoy replies**, or else the organization's provider. A provider is self-hosted when its profile says `hosted = false`. **A hosted provider is never used for this and cannot be chosen for it**: what an intruder typed would leave your network;
- the decoy's sensor uses research capture;
- the client has not opted out: **Decoys answer with the self-hosted model** in the onboarding wizard's first step (on by default), and **Decoy replies** on the client page;
- the client's decoys asked fewer than **Decoy replies per client per day** times today (500 by default).

Bounds: the model has 3 seconds; the decoy sends at most 2 KB of input and its persona, never the client's name; a connection asks at most 24 times; the same input in the same conversation gets the same answer for an hour. No reply is stored. The evidence marks an HTTP page the model wrote, with the profile under **Answered with**. Agents of 0.2.3 never ask. See [Decoy replies](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/llm-replies.md).

### Who calls the model

On Docker Compose the manager has no route out, so the **ai-worker** writes the replies. The two share an internal network of their own, `ai`, which holds nothing else. The manager posts each request to the ai-worker's relay, and the ai-worker calls the self-hosted provider the settings name, then answers. The manager keeps the daily budget, the cache and the limit of four requests at once.

- **Start the ai-worker**: add `ai` to `COMPOSE_PROFILES` in `.env` and run `docker compose up -d`. The same worker writes the incident summaries.
- **The provider must be reachable from the ai-worker.** A model on the Docker host is at `http://host.docker.internal:11434`, or at the host's LAN address. A model that listens on the host's loopback only cannot be reached: start Ollama with `OLLAMA_HOST=0.0.0.0`. Keep `allow_private` and `allow_http` on the profile for such an address.
- **The relay needs no setup.** Both sides derive its key from the manager's secret key. Neither side logs what an intruder typed.
- While replies are on and the ai-worker is not running, decoys stay scripted, the client page's **Decoy replies** says why, and **Settings, Health and backups** lists it as a problem.
- **The model must answer in 3 seconds.** On 4 CPU cores with no GPU, `qwen2.5:0.5b` answered in about a second but wrote weak replies, and `qwen2.5:1.5b` took over 3 seconds, so every decoy answered from its script. For replies worth having, serve a model of a few billion parameters on a GPU. A slow model costs nothing but its own time.

Without Compose, the manager calls the provider itself.

## See also

- [Incidents and Response](Incidents-and-Response)
- [Reports and Usage](Reports-and-Usage)
- [Configuration Reference](Configuration-Reference)
- [Security Model](Security-Model)
- [Lateral Movement and Research](Lateral-Movement-and-Research)
- Repository docs: [ai.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/ai.md), [llm-replies.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/llm-replies.md)
