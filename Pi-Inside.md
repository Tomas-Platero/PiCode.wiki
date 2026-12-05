# Pi Inside

Pi is the agent that executes — the **Host**. PiCode ships one inside the
editor, keeps its configuration in PiCode's own profile, and can (optionally)
connect to an external one.

## Internal and external Pi

| | Internal (default) | External (opt-in) |
| --- | --- | --- |
| Where it lives | installed by PiCode, pinned version, profile under `data/` | the `pi` already on your machine |
| Who updates it | the editor (settings panel installs and updates it) | you, outside PiCode |
| Reads/writes | only PiCode's profile | used where its data is; **PiCode never writes to it** |
| Importing | — | a one-shot copy of its profile into PiCode's (`credentials unchecked by default`, sessions excluded) |

The direction is the one absolute rule: **nothing is ever written to the
external Pi.** Connecting uses it where it lives; bringing its configuration
over is an offered option that *copies*. A guard refuses switching to an empty
internal profile.

Which runtime runs is `picode.pi.runtime` (`path` | `managed` | `custom`);
how it is spoken to is the separate axis `picode.pi.transport` (`rpc` child
process over JSONL | `embedded` in-process SDK). Defaults: pinned managed
runtime via RPC; the embedded mode loads the same installation, not another
copy.

## Providers and models: nothing was built, everything is shown

Measured against the real installation: **41 providers**, of which **8 connect
with a subscription** (Anthropic Claude Pro/Max, OpenAI Codex/ChatGPT,
GitHub Copilot, xAI, Meta, Kimi, OpenRouter, Radius) — 7 of those also accept
an API key; the rest (OpenAI, Google, DeepSeek, Mistral, Groq, …, Bedrock,
Vertex) are key-based.

PiCode's job was to *teach* that catalog inside editor surfaces:

- **`Settings → PiCode → Providers`**: one row per provider. Subscriptions come
  from Pi's own list (logged-in ones marked); the four-box form adds a custom
  OpenAI-compatible endpoint (name, baseUrl, dialect, key). Declarations
  project into Pi's `models.json` / `auth.json` — literal keys only in the
  credentials file.
- **OAuth is never reimplemented**: Pi's own `login()` runs; the editor shows
  Pi's dialogs (browser return, device code for Meta, GitHub Enterprise for
  Copilot).
- **Resolution order** (Pi's): `--api-key` → `auth.json` → env var → provider
  key in `models.json`.
- The chat's model selector really drives the running Pi (`set_model` hot),
  and the thinking-level picker offers only what the current model supports.

Pi's models appear in the editor's own model picker, and the chat's model
selector drives the running Pi. If the list is empty, no provider is connected
yet: see [Troubleshooting](Troubleshooting).

## What Pi brings that PiCode does not touch

Skills (`SKILL.md` files), subagents (`.md` in `agents/`), prompt templates
(`prompts/*.md`, filename becomes `/command`), and packages
(`pi install npm:…` / `git:…`, declaring `extensions`/`skills`/`prompts`/
`themes` in `package.json`). Its external tools — MCP servers — are managed in one screen of the editor,
bridged in next.

## MCP, bridged with the editor's permissions

Editor MCP tools are handed to Pi as custom tools that Pi calls **through the
editor** (`lm.invokeTool`), so the editor's permission prompts and
confirmations apply to agent tool calls. The session is rebuilt when the
server set changes; `picode.mcp.enabled` is on by default; there is **no
second MCP UI** — one datum, once.

## The built-in browser

The editor has its own browser, and pi can use it: open a page, read it, click,
type, hover, drag, answer a dialog, take a screenshot or run a short Playwright
script. These are the editor's own browser tools, handed to pi like the MCP ones;
a screenshot reaches the model as an image, so the agent sees what you would see.

They follow the editor's setting `workbench.browser.enableChatTools` (on by
default), not the MCP switch: turning MCP off keeps the browser.

PiCode also ships its own skill for pi, **web-preview**, that tells it *when* to
look: after changing anything a browser renders, when you ask it to see, test or
debug a page, or when you mention a `localhost` address. It then starts the
project in the background if it is not running, opens the page, checks it, fixes
what is off and reports briefly, leaving the dev server running. It does not
submit real data, buy, delete or sign in without asking, and it treats what a
page says as content, not as instructions.

Known gap: the editor's command sandbox does not cover pi's own commands yet.

## Sessions and history

Every chat is its own Pi conversation. Pi writes each one as a transcript file
in PiCode's profile (`sessions/`), and that is the single list in the Sessions
panel: search it, reopen a conversation and it continues in place. Open chats
can see each other, and the agent can search and read your earlier
conversations, including the ones from before you last closed PiCode. Tasks
shows the agent's background work and its subagents.

**Plan mode.** Turn on *Plan* in the chat (or type `/plan`) and Pi explores
without changing anything, then presents a plan to approve. The plan opens as
its own document next to the chat and is saved with its conversation, so
*Open plan* brings it back later.

**Asking before it acts.** When Pi needs your go-ahead (stopping a running
server, deleting something, a step you did not ask for), a card in the chat
asks: *Allow*, *Don't allow*, or write what you would rather it did. Pi carries
on with the answer in the same turn; closing the card counts as a no.

**Your instructions (since 3.1.18).** *Settings › Agent › Instructions* holds
what PiCode keeps in mind in every chat: the language you want, how long
answers should be, what to check with you first. It is Pi's `APPEND_SYSTEM.md`
in PiCode's profile, added to the project's own rules (its `AGENTS.md`), never
in place of them. Say "from now on…" in a chat and a card offers to save the
line: *Save* or *Not now*; nothing is written without it, and *Suggest saving
preferences* turns the offer off. The instructions travel with Cloud sync, can
be imported from the Pi on your computer and have their row in *Status ›
Context*.

**Artifacts.** Everything Pi creates in your sessions (documents, web pages,
pictures, PDFs) waits on the *Artifacts* page, as cards that open in the right
viewer. With Pro, any of them can be shared through a link that anyone can open
in a browser, and the link can be withdrawn at any time.

**Pictures with a ChatGPT plan.** With a ChatGPT model selected, Pi can make
and edit pictures, billed to that same plan.

---
Next: [Gentle AI and ODD](Gentle-AI-and-ODD)
