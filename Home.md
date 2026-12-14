# 🧠 PiCode

**An agentic code editor with its own AI inside — not an assistant you
install afterwards.**

PiCode is a free, open-source editor built from the VS Code source, with
the [Pi][pi] coding agent and the [Gentle AI][gentle] workflow harness
living in the editor core. Open it, connect a provider, and the agent is
already there: the chat, your providers, your memory and your skills.

> **Powered by Gentle AI.** PiCode uses [Gentle AI][gentle] — its workflow (ODD),
> its subagents and its review tools — and its [Engram][engram] memory, made by
> [Gentleman Programming](https://github.com/Gentleman-Programming). Go star their
> projects: a good part of what makes PiCode useful is theirs.

> **Free and complete.** No feature is held back and nothing needs a
> server. The paid part is cloud sync of your profile — never a locked
> feature.

## ⚡ The 30-second version

1. **Download** a release and unzip it (Windows x64 today).
2. **Open it.** A setup window comes first, in your computer's language:
   PiCode takes you through it, from your account to your model and theme.
   Every step can be skipped, and `PiCode: Set up PiCode` brings
   it back later.
3. **Open the editor's chat** and ask the agent to do something.

Your whole setup lives in a `data/` folder beside the executable. Delete
that folder and PiCode is clean; copy it and your setup moves with you.

## 📥 Get it

Download the latest release, unzip it or run the installer, and you are
ready. PiCode looks for updates by itself and offers them when one appears.

[Download the latest release][releases] ·
[Download page][download] ·
[Verify your download](Getting-PiCode)

## 🌟 What you get

- 🔍 **Work you can trust (since 4.0).** *Go Back in Time* undoes any request,
  even days later and even a file deleted by a command. Files the agent changed
  stay marked until you open them. When it finishes, it lists what you asked for
  and which command proved each point. *Pulse and Savings* shows which model
  works best for you and what you have saved.
- 🗂️ **Everything it makes, opened inside (since 4.0).** Spreadsheets, Word
  documents, PDFs, video and audio open right on the Artifacts page.
- 💬 **AI chat, built in.** Streaming answers, tools, reasoning and your
  project's context, right in the editor. Type `@` to point it at a file of
  your project. It reads your code, edits files
  and runs commands on its own; the MCP servers you connect in the editor
  still ask first.
- 🔌 **Your AI providers.** Connect with an API key or a subscription
  (ChatGPT, Claude, Copilot, Google AI Ultra, Grok, Kimi, Meta, OpenRouter…), or declare
  a compatible endpoint. Pick the model per conversation.
- 🤖 **Two ways of working: Agent or Editor.** *Editor* is the VS Code you
  know. *Agent* moves the same editor around the conversation: your sessions
  on the left, the chat in the middle and a review bar on the right. Switch any
  time with the robot button, no restart.
  See [Two Ways of Working](Layouts-Agent-and-Editor).
- 🧭 **A status column.** In Agent, next to the chat: where the agent works, your
  MCP servers, the lines you changed (click it to review every change in one
  tab), the tasks the chat has out and what your memory holds.
- 🌍 **13 languages.** The editor, the setup and everything PiCode adds are
  translated; the setup opens in your computer's language and gets it ready for
  the editor. See [Languages](Languages).
- 🚀 **First-run setup.** A window of its own, before the editor: language,
  layout, agent, model, theme and extras. Change any of it later.
- 🎨 **Themes.** A gallery that shows each theme's real colours, read
  from the theme itself: hover to try it on, click to keep it.
- 🧩 **MCP servers in one place.** Add, edit, switch off or remove the
  agent's external tools, including servers that speak the newest MCP
  version (2026-07-28). pi calls them through the editor, so its
  confirmations and permissions apply.
- 🌐 **It checks its own web work.** The agent drives the editor's built-in
  browser: after changing a page it starts the project, opens the page, reads
  it or takes a screenshot, tries what it changed and fixes what is off before
  saying it is done. See [Pi Inside](Pi-Inside#the-built-in-browser).
- 📊 **A status panel that tells the truth.** Which pi is answering, its
  version, your providers, every MCP server and its state, the model and
  thinking level in use, what the session has cost.
- 🧠 **Gentle AI and Engram, built in.** The ODD method, specialised
  subagents and a memory your agent keeps between conversations — nothing to
  install.
- 🗂️ **Sessions and Tasks.** Every conversation is kept per project: search
  it, reopen it, read it. The agent can also search and read your earlier
  conversations, and Tasks shows what its subagents are doing.
- 🩹 **Small updates.** Hotfixes and minor updates arrive as a small download
  that is verified, applied on a copy and rolled back by itself if the new
  version does not start. See [Updates and Hotfixes](Updates-and-Hotfixes).
- 📈 **Context and plan limits in sight.** Status shows what fills the
  conversation, part by part, with a one-click *Compact session*; a ring beside
  the chat fills up as you use your ChatGPT, Claude or NaN plan.
- 🎁 **What's New you can try.** After an update, a window explains each
  novelty with a demo you can play with and a button that does it for real.
- 📥 **Import, one item at a time.** Bring packages, themes, extensions,
  settings and shortcuts over from another pi or from VS Code.
- ☁️ **PiCode Account.** A window of its own. Free gives you the account; **Pro**
  adds cloud sync of your profile (chosen part by part, encrypted) and your
  GitHub and Jira issues beside your code, ready to hand to the agent with
  *Fix with pi*. See [Cloud Sync](Cloud-Sync).

## 🗺️ Where to go

| You want to… | Read |
| --- | --- |
| See whether it is for you | [What PiCode Is](What-PiCode-Is) |
| Install or update it | [Getting PiCode](Getting-PiCode) |
| Reach a working agent | [Set up PiCode](First-Run-and-the-Wizard) |
| Choose how the editor is laid out | [Two Ways of Working](Layouts-Agent-and-Editor) |
| Use PiCode in your language | [Languages](Languages) |
| Connect a provider or model | [Pi Inside](Pi-Inside) |
| Sync across machines | [Cloud Sync](Cloud-Sync) |
| Understand how updates arrive | [Updates and Hotfixes](Updates-and-Hotfixes) |
| Fix something | [Troubleshooting](Troubleshooting) |
| Ask a common question | [FAQ](FAQ) |
| Build or contribute | [Building PiCode](Building-PiCode) |
| Understand the design | [Architecture](Architecture) |
| Look up a term | [Glossary](Glossary) |

## 🧩 The pieces it stands on

- **[VSCodium][vscodium] / [VS Code][vscode]** — the editor itself. MIT
  source, rebranded, with Copilot and telemetry taken out.
- **[Pi][pi]** — the coding agent: its loop, tools, providers, models,
  packages and skills.
- **[Gentle AI][gentle] + [Engram][engram]** — the ODD workflow, its
  subagents and review tools, and the persistent memory.

All three are MIT-licensed, and their licence notices ship with the editor.
PiCode is an independent project, not an official distribution of any of them.

## 📊 Quick facts

- **Current release:** PiCode `4.0.8`.
- **Editor base:** built from the VS Code source. The editor reports
  `1.149.x` so extensions keep installing; the source descends from
  VS Code `1.135.0`.
- **Bundled agent:** Pi `1.10.0`, pinned and installed from inside the
  editor.
- **Platforms:** Windows x64.
- **License:** MIT. Available in 13 languages; the code and its default copy are English.

---

This wiki is the public synthesis. Its sources are the repository's
[`docs/`][docs] papers and its decision records; when they disagree, they win.

[pi]: https://pi.dev
[gentle]: https://github.com/Gentleman-Programming/gentle-ai
[engram]: https://github.com/Gentleman-Programming/engram
[vscode]: https://github.com/microsoft/vscode
[vscodium]: https://github.com/VSCodium/vscodium
[releases]: https://github.com/Tomas-Platero/PiCode/releases
[download]: https://www.getpicode.app/#download
[docs]: https://github.com/Tomas-Platero/PiCode/tree/master/docs
