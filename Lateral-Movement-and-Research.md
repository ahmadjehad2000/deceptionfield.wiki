# Lateral Movement and Research

What 0.2.4 adds to catch an intruder moving through a network, and to learn what they do there. Each surface has its own page in the repository's docs; this page says what each is for, where to turn it on and what it raises.

## Protocol decoys

29 fake servers of the services intruders move through. Each speaks enough of its protocol to read who signs in and how the client speaks, then refuses (or, with research capture, lets some go further):

| Group | Protocols |
|---|---|
| Windows and directory | SMB, Remote Desktop, LDAP, SQL Server |
| Databases and stores | MySQL, Redis, PostgreSQL, MongoDB, Elasticsearch, Memcached |
| Remote access and files | Telnet, FTP, VNC, Git, SNMP |
| Containers and clusters | the Kubernetes API, the Docker Engine API |
| Mail and messaging | SMTP, POP3, MQTT, SIP |
| Devices | printers (IPP), DICOM and HL7 over MLLP (medical systems), Android debugging (ADB), TR-069 (routers) |
| AI model servers | Ollama, OpenAI-compatible APIs (vLLM), ComfyUI |

Add one to a plan as a listener with that protocol (`{id: files, protocol: smb, port: 445}`), in the console under **Operations, Deployments**. The agent serves them on every OS, as does the Docker sensor on ports from 1024. A port below 1024 goes only to an agent that can bind one (root on Linux; any agent on Windows and macOS). On Windows, Windows itself holds 445 and usually 3389, so put SMB and Remote Desktop decoys on a Linux agent or another port.

- A Windows domain account signing in raises `decoy-lateral-movement` (critical), with the account, domain, workstation, NTLM version and the client's Windows version.
- The client tool is named when its fingerprint is a known one: impacket, NetExec, smbclient, nmap and others.
- An NTLM, MySQL or VNC challenge-response is tested against the client's planted passwords at once and only an HMAC of it is kept. The challenge and response are never stored, so nothing crackable reaches the database.
- A password sent in clear is kept as a keyed fingerprint and a shape (length, character classes, a mask), and with research capture also as encrypted cleartext.
- Other rules: `decoy-exploit-attempt` (critical) for known attacks such as a Redis rogue master, `COPY ... FROM PROGRAM`, a Docker host escape, a MongoDB ransom note, SIP toll fraud or an SMTP open relay; `password-spray-detected` (high); `medical-device-probed` (high, only service names are kept, never patient data); `kube-api-probed`, `printer-probed` and `ai-api-prompt-captured` (medium). A prompt's text is kept only with research capture.
- **Files written to the SMB decoy.** Under research capture a guest can connect to a share and write files (10 MB each at most). Each file is kept as a payload, never run, and raises `payload-retrieved`.

See [Protocol decoys](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/protocol-decoys.md).

**SSH.** An agent serves an SSH decoy itself. It records every password tried, the client's version and HASSH and the keys offered, and never lets anyone in; for whole sessions use Cowrie. The host's own sshd usually holds port 22: put the decoy on other addresses (`listen_on`) or another port. See [SSH](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/protocol-decoys.md#ssh).

## Breadcrumbs

Credential files planted on endpoints by the agent: a FileZilla site, a MySQL option file, an SMB credentials file, a Git credential store, a Redis URL, and `.rdp` connection files. Each points at a protocol decoy, and each copy has its own password. Add them on the client page (**Breadcrumbs**, client admins). Using one raises `breadcrumb-followed` (critical), and the evidence names the host the copy was read on: that host is compromised.

**Where they go.** On every agent, or on the agents or groups you choose, and, for the edits below, in the profiles of the accounts you name or all but those. **Change** on a breadcrumb's row moves it later; only the agents whose files change are touched.

**Edits in each user's profile.** The agent can also add a host entry to `~/.ssh/config`, command lines to bash, zsh and PowerShell history, and PuTTY and WinSCP saved sessions in signed-in users' registry hives. It records each change before making it and takes exactly that out on withdrawal, so a file returns byte for byte to what the user had. Nothing in a file marks the entry as bait.

**Used at another client.** A decoy knows its own client's planted passwords. For a decoy on the internet, an MSSP admin can turn on **Recognise passwords planted at any client** on that client's Settings tab (off by default). A stolen password used there opens two critical incidents: one there, *planted at another client*, and one at the client it was stolen from, which names the host. Neither client sees the other's name; your own people see both, linked.

See [Breadcrumbs](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/breadcrumbs.md).

## Decoy hosts

An agent running as root (Linux, macOS) or as an administrator (Windows) claims up to 16 private IPv4, or unique local and global IPv6, addresses that no device has, and every decoy it serves answers there too. Before claiming an address it checks that nobody has it (ARP probes, or the system's own duplicate address detection for IPv6 and on Windows), and it gives the address up the moment another device claims or probes for it. An ARP request or neighbour solicitation for a decoy address, or a connection that reaches one, even an empty port scan, raises `decoy-host-contacted` (medium). Without Npcap, a Windows agent sees connections only. Add a `decoy-host` listener with `addresses` to the plan, and keep the addresses outside your DHCP pool. The Docker sensor cannot hold decoy hosts.

See [Decoy hosts](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/decoy-hosts.md).

## Name poisoning detection

Every agent (Windows, Linux and macOS) asks the LAN, every 10 to 20 minutes, for bait names that do not exist, over LLMNR, NetBIOS and mDNS. Only a poisoner such as Responder answers for a name that is not its own, so an answer raises `name-poisoning-detected` (high) with the poisoner's address. Add a `poison-watch` listener with `names` to the plan, and never use the name of a real device.

See [Name poisoning detection](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/name-poisoning.md).

## Web app traps

A canary token of kind **Web app trap** (group **Web apps** in the token form) gives settings for a middleware in your own web application: Python (WSGI, ASGI, Django) or Node (Express). It answers decoy routes such as `/.env` with Not Found and reports them (`web-decoy-route-hit`, medium). It reports a honey cookie that comes back changed (`web-honey-cookie-tampered`, high) and a hidden form field that was filled in (`web-honey-field-filled`, low). Reports are signed with the trap's key. The packages are attached to each release with a signed `sdk-SHA256SUMS`; they are not on PyPI or npm.

See [Web app deception](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/web-deception.md).

## Research capture

On by default for every deployment, new and upgraded. On top of what every deployment keeps (user names, password fingerprints and shapes, tool fingerprints), protocol decoys, HTTP sign-ins and the SSH decoy (Cowrie) keep:

- whole sessions: Cowrie's SSH sessions, the agent's Telnet shell, and Redis, MySQL and FTP answering as open servers;
- the commands of a session;
- the cleartext of a password sent in clear, encrypted at once and kept for `[research] retention_days` (30). An MSSP admin can reveal it, and every reveal is audited.

Switch a deployment to **Standard** on the client page (**What decoys capture**, MSSP admins). Switch the whole organization in **Settings, Capture and research, What decoys keep** (or `[capture] default = "standard"`), or with `DF_CAPTURE=standard` at install. The retention is on the same tab. `research export` writes it all as JSON lines or CSV. Research capture keeps personal data (user names, passwords, commands): check it against your contracts and data-processing terms.

See [Research capture](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/research.md).

## Payload fetching

When an intruder in a decoy asks it to download something (`wget`, `curl`, a Redis rogue master), the fetch worker fetches the URL through the bundled Tor client, so the intruder's server never sees your address. It keeps the file gzipped and unrun, hashes and types it, and checks it against URLhaus. That raises `payload-retrieved` (high), and an MSSP admin can download the sample. Reverse DNS for source profiles also goes through this Tor client. It is on for new installs (`DF_FETCH=1`) and off on upgrade until you turn it on in **Settings, Payload fetching** and add the `fetch` profile; see [Backup, Restore and Upgrades](Backup-Restore-and-Upgrades#023-to-024rc1).

See [Payload fetching](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/payload-fetching.md).

## Several servers on one agent

An agent on a host with several addresses is, by default, the same server on each: the same names, versions, certificates and ports. On the agent's page, **Settings, Servers it pretends to be** makes every address a server of its own, or names the ones you want, each with its own system (Windows Server 2016 to 2022, Ubuntu, Debian or Rocky, or a drawn one), versions, names, uptime, keys and certificates. In the manifest, `listen_on` serves a listener on some addresses only, so each server can have other ports. Off until you set it. What still ties them together is the network card and the kernel. See [Several servers on one agent](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/fingerprinting.md#several-servers-on-one-agent).

## Harder to recognise as decoys

- Each sensor's decoys draw a consistent **persona**: OS, versions from one real release, Windows and Linux host names, a domain, an uptime and a last sign-in, so two clients' decoys never look alike. Windows decoys answer with TTL 128 and others with 64, the first answer waits a few milliseconds at random, and certificates and decoy files are back-dated. The client page's **Decoy identity** shows what each sensor drew and can **Draw new identities**. Cowrie gets its own host name, kernel and OpenSSH build per install (`cowrie-persona.sh`). Redis's key count, memcached's memory limit, Ollama's models, ComfyUI's server header and a printer's URI come from the persona too. A fingerprint suite probes every decoy against known honeypot tells, and compares every decoy's answers under eight personas, token by token. See [Fingerprint resistance](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/fingerprinting.md).
- With a **self-hosted** model configured (Ollama or an OpenAI-compatible server you run), research decoys answer what they have no script for: Telnet's shell, unknown web pages, POP3 message bodies and the fake AI APIs' completions. A hosted provider is never used. Each reply has 3 seconds and a per-client daily budget (500); without an answer the decoy gives its scripted one. Replies are marked as generated in the evidence. On Compose the `ai-worker` calls the model, so it must run (`ai` in `COMPOSE_PROFILES`). See [AI Summaries](AI-Summaries#decoy-replies) and [Decoy replies](https://github.com/ahmadjehad2000/deceptionfield/blob/main/docs/llm-replies.md).
- An optional **tarpit** (`tarpit: true` on a TCP or HTTP listener) holds scanners endlessh-style: an agent holds at most 64 connections at once, each for at most 30 minutes. Only agents hold tarpits.
- Research sessions can be **replayed**; see [Sharing, Replay and Campaigns](Sharing-Replay-and-Campaigns).

## See also

- [Decoys and Canary Tokens](Decoys-and-Canary-Tokens)
- [Incidents and Response](Incidents-and-Response): the rule table
- [Deploying Agents and Sensors](Deploying-Agents-and-Sensors)
