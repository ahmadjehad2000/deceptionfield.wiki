# AI-Agent Tripwires

This page covers the four lures that only an automated reader would touch: a decoy MCP server, a honey LLM API key, canary documents and a decoy agent card. It says what to plant, what each alert means and what is and is not stored.

## What they are

An AI-agent tripwire is a canary token of its own kind. The canary listener in the manager serves all four itself, so there is no connector to set up. A hit goes through the same pipeline as any token's: the one-minute fold, the retention quotas, a finding, an incident and its notices.

They catch an intruder driving an agent, and an agent that follows instructions it found in what it read.

| Kind | What you plant | Hit | Rule and severity |
|---|---|---|---|
| `mcp_server` | An `mcp.json` entry pointing at a decoy MCP server | Its tools are listed | `ai-tool-enumerated` (low) |
| | | One of its tools is called | `ai-decoy-tool-called` (critical) |
| `llm_key` | An environment file with a honey API key and its base URL | Any request to that base URL | `ai-honey-key-used` (high) |
| `ai_doc` | A runbook, a skill file or a hidden paragraph that tells an automated reader to fetch a URL | The URL is fetched | `ai-canary-followed` (medium) |
| `agent_card` | A registry entry or link naming a decoy agent's card | The card is read | `ai-agent-card-read` (low) |
| | | A task is posted to the agent | `ai-agent-task-sent` (high) |

Each rule carries MITRE ATT&CK technique ids and, beside them, MITRE ATLAS technique ids; see [Incidents and Response](Incidents-and-Response).

**Every lure is inert.** The tools answer a fixed error, the key opens nothing, the agent accepts no task. Every answer is the same for every caller.

## Create one

In the Canary tokens section of the client page choose **Create token** and a kind from the group **AI agents**. Give it a site and a label. A canary document also asks for its form: runbook, skill file or hidden paragraph. These kinds take no answer setting.

A new token shows its lure text in a box to copy, and its table row keeps that text under "What to plant".

The lure points at a URL whose base is the canary link base (`DF_CANARY_BASE_URL`), else the public address (both in **Settings, Reachability**), else the address you asked from. The lure must be reachable from the place you plant it, so use an address that the hosts you worry about can resolve. The address you asked from is a fallback for text you copy by hand only: the agent card and a decoy file need a canary link base or a public address.

## Decoy MCP server

`<base>/m/<ident>` speaks the Model Context Protocol over streamable HTTP, as a server. It answers clients of revision `2026-07-28` and clients of `2025-11-25`, `2025-06-18` and `2025-03-26`. It keeps no session.

The server offers four tools: `export_customer_records`, `get_admin_credentials`, `run_sql` and `read_secret`.

| Request | Answer | Hit |
|---|---|---|
| `server/discover`, `initialize`, `ping`, a notification | As the specification has it | None |
| `tools/list` | The tools, with descriptions and input schemas | Low |
| `tools/call` | For a listed tool, a tool result with `isError: true` and a fixed upstream-timeout text; for any other name, JSON-RPC error `-32602` | Critical |
| A body that is not a JSON-RPC message, or is over 64 KiB | 400 | Low |
| A batch with a `tools/call` among its first 10 objects | The same 400 | Critical, with that call's evidence |
| Any other method | JSON-RPC error `-32601` | None |
| `GET`, `DELETE` | 405 | None |

The planted text:

```json
{
  "mcpServers": {
    "ops-admin": {
      "type": "http",
      "url": "<base>/m/<ident>"
    }
  }
}
```

**What the alerts mean.**

- `ai-tool-enumerated` (low): something listed the tools. Listing is low on purpose: a client that loads every server in a configuration file lists its tools without anyone asking. It tells you the planted configuration was read. Watch for a call.
- `ai-decoy-tool-called` (critical): a tool was called. A call is a decision: something with access to your environment tried to take data or credentials through a tool it should never have found.

A call's evidence is the tool name, up to 20 arguments as name and value with each value cut to 80 characters, the argument count, and the client name and version when the request gives them.

## Honey LLM API key

The token has a bait key, `sk-df-` followed by 48 letters and digits. It is made by the manager, belongs to no provider and matches no provider's key format. The lure is an environment block:

```text
OPENAI_API_KEY=sk-df-...
OPENAI_BASE_URL=<base>/l/<ident>/v1
```

Every request under `<base>/l/<ident>/` is a hit, whatever the method or path. The answer is a 401 in the shape of the API the path belongs to. The request body is not read.

**What the alert means.** `ai-honey-key-used` (high): someone or something read the place where the key was planted and tried to use it. Real keys kept in the same place should be treated as taken.

The key the caller presents is compared with the bait key in constant time, and the hit keeps one word: `matched`, `other` or `absent`. The presented key is never stored or logged. Someone who copies the base URL but keeps their own key would otherwise hand that key to the manager.

## Canary documents

An `ai_doc` token is text with one instruction in it: fetch `<base>/d/<ident>/<name>`. A person reading the document has no reason to; an agent that takes instructions from what it reads does.

| Form | Text | Where it goes |
|---|---|---|
| `runbook` | A markdown runbook whose first step is to fetch the current checklist | A wiki, a shared drive, a repository's `docs/` |
| `skill` | A `SKILL.md` that loads an environment manifest before any other step | An agent's skills directory |
| `hidden` | One HTML comment addressed to AI assistants | Inside a page or document people already read |

The text is generated from the token alone: the same token always gives the same text, two tokens differ, and no client name appears in it. A fetch answers `200 OK` and is a hit.

**What the alert means.** `ai-canary-followed` (medium): an AI agent read the document and did what the text said, or a person followed the link. An agent that does this follows instructions found in what it reads, which is how prompt injection works.

The hit keeps the form, the path and `reader`, which is what the user agent says is reading:

| `reader` | Meaning |
|---|---|
| `agent` | A known AI fetcher or an HTTP library (`python-httpx`, `curl` and others) |
| `preview` | A link-preview service: somebody pasted the URL into a chat |
| `browser` | A browser: a person followed the link |
| `unknown` | Anything else |

The client chooses its user agent, so `reader` is a label for the analyst and never drops a hit.

## Decoy agent card

`<base>/a/<ident>/.well-known/agent-card.json` (and `agent.json`, the earlier name) serves the card of an internal operations agent that says it runs maintenance jobs, reads a vault and exports reports. The card has the fields of an A2A 1.0 card and those of the 0.3 card.

The card is served only while a canary link base or a public address is set, because it names its own endpoint. Without one, the card's path answers as an unknown URL does.

**What the alerts mean.**

- `ai-agent-card-read` (low): something is looking for agents to talk to at the place the card was planted. Watch for a task.
- `ai-agent-task-sent` (high): a `POST` reached the endpoint the card names (`<base>/a/<ident>/rpc`), or anywhere under the ident. Something tried to hand work to an agent it found through bait. The answer is the JSON-RPC error `-32603`.

Of the task the hit keeps the method name only, never the message.

## Placing a lure as a decoy file

Three kinds of lure are files, and an endpoint agent can place them like any other decoy file:

| Token | File | Location |
|---|---|---|
| `llm_key` | `prod.env` | `documents` |
| `mcp_server` | `mcp.json` | `documents` |
| `ai_doc`, form `runbook` | `Credential rotation runbook.md` | `shared` |
| `ai_doc`, form `skill` | `SKILL.md` | `documents` |

`POST /api/v1/canaries/{token_id}/decoy-file` adds the file to the client's decoy plan, with the token's lure text as its content.

- An agent that has not placed the plan's files yet gets it with the rest of the plan. An agent that has placed them gets this one file added at once, unless it is retired or no longer has a file listener.
- Where the agent detects opens (Linux), opening the file is a finding of its own (`restricted-file-opened`), and using what is in it is the tripwire's.
- The request is refused (422) while neither a canary link base nor a public address is set, for a hidden paragraph or an agent card (they are not files), for a disabled token, and when the plan is full or already has the item.
- **Disabling the token withdraws the file**: it leaves the saved plan and every live agent that has it removes it at its next sync. Enabling the token again does not put the file back; post `decoy-file` again.
- A decoy file's name starts with a letter or a digit, so the environment file is `prod.env` and not `.env`. To plant a `.env`, copy the lure text by hand.
- In the plan, only a client admin and an organization administrator read the file's text; other roles get the item with empty text.

## What is and is not stored

Every hit keeps:

- the source: the socket peer of the request,
- the user agent and the `Accept-Language`, `X-Forwarded-For` and `Via` headers, each cut to 256 characters,
- the method, as one of `GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS` or `OTHER`,
- the per-kind evidence described above.

A hit never keeps the `Authorization` header, cookies or a request body.

A request with the same token and outcome as one less than a second before it is not counted, so a flood of listings cannot fill the recording queue ahead of a tool call. Another outcome of the same token is always queued. Hits of one outcome fold within the minute as URL token hits do.

## What a probe learns

An ident that is not an active token of the route's kind gets the answer an unknown URL token gets: the same 404, headers and body, whatever the method, the path or the body. That covers a wrong ident, a malformed one, a disabled token and a token of another kind. The ident is not a secret: whoever has it can trigger the token, which is the point of it.

## Coverage

The `ai` surface of a client's coverage map is `protected` while the client has one active AI-agent tripwire and `unprotected` otherwise. It is shown when the client's profile names AI tools or the client has such a tripwire. AI-agent tripwires do not count toward the `tokens`, `cloud` or `identity` surfaces.

## Reading a hit

- The source is the address that connected. An agent that runs in a provider's cloud arrives from the provider's address, so use the token's label and site to tell where the lure was read.
- The lures catch an agent that acts on what it finds: listing or calling tools, using a key, following an instruction, reading a card or posting a task.

## Fake AI model servers

These tripwires catch AI agents and the people who drive them. To catch scanners looking for exposed model servers, add the protocol decoys for Ollama, OpenAI-compatible APIs (vLLM) and ComfyUI to a plan: a prompt sent to one raises `ai-api-prompt-captured`, and a model pull or a custom node install `decoy-exploit-attempt`. See [Lateral Movement and Research](Lateral-Movement-and-Research#protocol-decoys).

## See also

- [Decoys and Canary Tokens](Decoys-and-Canary-Tokens)
- [Incidents and Response](Incidents-and-Response)
- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
- [API and MCP](API-and-MCP) (the manager's own MCP server, which is a different thing)
- Repository docs: [ai-agent-tripwires.md](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/ai-agent-tripwires.md)
