# Cloud Sync

**PiCode Cloud keeps your editor settings and your Pi profile in step across
machines.** It is the paid half of the plan (**Pro**); the program itself stays
free and complete without it. The free account links your editor but stores
nothing. Everything below is what the code actually does.

Sync is **bidirectional and per resource**: the engine pulls what changed on
another machine, pushes what changed here, and merges when both sides moved.

## What syncs, and where it comes from

| Resource | What it carries | Where it lives locally |
| --- | --- | --- |
| `settings` | editor settings | `data/user-data/User/settings.json` |
| `keybindings` | keyboard shortcuts | `data/user-data/User/keybindings.json` |
| `snippets` | code snippets | `data/user-data/User/snippets/` |
| `tasks` | build tasks | `data/user-data/User/tasks.json` |
| `prompts` | prompt templates | `data/user-data/User/prompts/` |
| `mcp` | MCP servers | the MCP configuration |
| `extensions` | installed extensions | the editor's extension inventory |
| `globalState` | UI state (theme, last-used model…) | `data/user-data/User/globalStorage` |
| `profiles` | editor profiles | `data/user-data/User/profiles/` |
| `piProfile` | **your agents** (shown as *Agents* on screen) | `data/pi-agent` |

`piProfile` is the resource that makes PiCode different from plain settings sync:
it carries the agent harness — `agents/`, `subagents/`, `skills/`,
`chains/`, `memory/`, `specpi/` and Gentle AI's choices in `gentle-ai/`, plus
`settings.json`, `models.json`, `mcp.json`, `subagents.json`, `trust.json` and
`mcp-adapter.json` — as a bundle of files. Merging is last-writer-wins per file;
a file changed on both sides becomes one whole-file conflict.

## Safe copies, memory and comments (since 4.0)

Three more Pro features. The first two are off until you turn them on, in
**Settings › Chat and agent**:

- **Safe copies in the cloud.** A copy of the files the agent changes goes to
  your account. Get them back on any computer with *PiCode: Recover Files from
  the Cloud*; they land in a new folder, so nothing is overwritten. Files that
  look like they hold keys or passwords stay on your computer.
- **Your memory on every computer.** The whole memory travels, **including the
  messages you wrote** to PiCode and to any other AI tool on that computer that
  shares it. It syncs on its own, or with *PiCode: Sync Memory Now*.
- **Comments on shared files.** Whoever opens a link you shared can leave a
  comment under the file, with no account. Read them with *PiCode: Comments on
  Shared Files*, ask the agent to fix it, and put the new version on the same
  link.

## Where you manage it

Everything is on one page: **Settings › Account › Cloud sync**. The settings menu (gear),
the Command Palette and VS Code's own sync notices all open it instead of
VS Code's sync list. It shows where your setup goes (this computer, the cloud,
your other computers), the state with its actions, and one switch per part.

**On a new computer (since 3.2.0)** the setup brings everything back as soon as
you sign in with Pro. And when files differ on two computers, one answer covers
all of them: PiCode says how many will change and asks before replacing them.

## Your agents, part by part (since 2.4.0)

The agents' bundle is split into parts, each with its own switch:

| Part | Files |
| --- | --- |
| Your instructions (since 3.1.18) | `APPEND_SYSTEM.md` |
| Agents | `agents/`, `chains/`, `specpi/` |
| Subagents | `subagents/`, `subagents.json` |
| Skills | `skills/` |
| Agent profiles | `gentle-ai/profiles.json`, `profile-fallbacks.json`, `models.json` |
| MCP servers | `mcp.json`, `mcp-adapter.json` |
| Models and providers | `models.json` |
| Agent settings | `settings.json`, `trust.json`, `gentle-ai/persona.json`, `permission-mode.json` |
| Memory notes | `memory/` |

A part switched off is left out of the merge on both sides: this computer
neither sends nor takes it, and the cloud copy stays for your other computers.
The choice lives in the `picode.sync.agentsSkip` setting.

## Keys stay on each computer (since 2.4.0)

`models.json` (providers) and `mcp.json` (MCP servers) can hold keys written in
full. Those never leave the computer: they are taken out before the file is
compared or sent, and a file that comes down gets back the keys this computer
already had. A value that only points at a key — an environment variable,
`${VAR}`, `!command`, `Bearer ${TOKEN}` — still travels. A file that cannot be
read as JSON sits the round out instead of reading as deleted.

The engine's version for this resource went from 1 to 2: a computer on an older
PiCode stops its sync and asks to update, instead of writing those files
without its keys.

## The journey

```
┌──────────────── PiCode, on your machine (data/) ────────────────┐
│  settings · keybindings · snippets · tasks · prompts · mcp       │
│  extensions · UI state · editor profiles   → data/user-data/…    │
│  Pi profile (agents, skills, memory, models…) → data/pi-agent    │
│                                                                  │
│            └───────────────────────┬─────────────────────────────┘
│                                    ▼
│     The native sync engine (VS Code's, in the background)
│       · reads each resource
│       · compares local vs remote vs the last synced base
│       · uploads what changed, pulls and merges what changed away
└────────────────────────────────────┬─────────────────────────────┘
                                     │  HTTPS + your account token
                                     ▼
                     https://www.getpicode.app/api/v1/…
                                     │
                        ┌────────────┴─────────────┐
                        ▼                          ▼
                 Firebase Auth               🔐 PiCode API (Vercel)
                 “who are you?”               · encrypts the content
                                              · stores and serves it
                                              · enforces the quota
                                                     │
                                                     ▼
                                             🗄️ Firestore (encrypted)
```

**When it runs:** on start-up, every five minutes, and whenever something
changes — with a short debounce so a burst of edits becomes one sync.

## How it is stored in the cloud

- **Manifest** — `users/{uid}/sync/manifest`: the latest version of each resource
  and a running count of the bytes used.
- **Content** — `users/{uid}/sync/resources/{resource}/{version}`: the content,
  already encrypted.
- **Encryption** — AES-256-GCM over the compressed content, server-side. The
  client only ever exchanges plaintext; the API encrypts on write and decrypts on
  read. The stored envelope is `picode-enc:v2:…`.
- **Retention** — the newest **20 revisions** per resource.
- **Quota** — Free: no storage (cloud sync is Pro) · **Pro ≈ 50 MB**.
- **Authentication** — Firebase Auth through the *PiCode Account* provider; the
  engine's requests carry the account's bearer token.

## What never leaves the machine

- 🔒 `auth.json` and its backups — credentials are machine-bound and are not part
  of the agents' bundle.
- 🔑 Keys written in full inside `models.json` and `mcp.json` (see above).
- 🚫 `sessions/`, `npm/`, `node_modules/`, `bin/`, `extensions/`, `tmp/`, `git/`
  and caches inside the profile.

## A separate channel: Pi sessions

Conversation transcripts are **backed up**, not continuously synced, over their
own resource:

```
<PiCode profile>/sessions/<project>/*.jsonl
        │  each file becomes its own opaque ref on the piSessionsBackup resource
        │  incremental by SHA-1: only files whose hash changed are uploaded
        ▼
    cloud  ·  a 7-day rolling window  ·  a 45 MB soft ceiling
           ·  deleting a transcript locally never deletes the cloud copy
```

It is driven by two commands: **`picode.backupSessions`** and
**`picode.restoreSessions`** (the latter asks for confirmation before writing back).

## What does not travel

Engram's memory store lives in `~/.engram` on the machine and is shared with
other agents there, so it is not part of the cloud profile (a known trade-off,
see [Gentle AI and ODD](Gentle-AI-and-ODD)).

## The profile is the unit

Everything above is designed around one idea: `data/` is a portable profile.
Copying it moves a whole PiCode; deleting it yields a clean one. Cloud sync is
that same folder travelling between machines, with credentials left out and
everything else encrypted before it crosses the wire.

---

Related: [Pi Inside](Pi-Inside) · [Distribution and Licensing](Distribution-and-Licensing) ·
[Architecture](Architecture) · [Roadmap and Known State](Roadmap-and-Known-State)
