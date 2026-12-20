# Roadmap and Known State

Honesty first: this page separates **shipped** from **in progress** from
**planned**. The authoritative internal list is
[`docs/TAREAS.md`](https://github.com/Tomas-Platero/PiCode/blob/master/docs/TAREAS.md)
(Spanish); this is its public mirror, and when the two disagree, the internal one wins.

## Shipped

- **PiCode compiles from its own source.** The repository *is* the editor, with
  the product identity in `product.json`; releases come out of the same build.
- **Local builds that keep to themselves** — `npm run build` makes PiCode as a
  portable pack, with its data in its own folder; it never touches the
  installed PiCode. Releases come from `master`, and only the newest stays.
- **Small updates** — Hotfix, Minor update and Release, with signed manifests,
  verified downloads and automatic rollback ([Updates and Hotfixes](Updates-and-Hotfixes)).
- **The agent in the editor's own chat**, with Pi's loop, tools and thinking
  levels, and the editor's context (folder, open file, selection, problems)
  travelling with each message.
- **Providers and models**: subscription sign-in and custom endpoints; Pi's
  models in the editor's own model picker.
- **A setup window of its own** before the editor opens (agent, model, theme,
  extras), reopenable with `PiCode: Set up PiCode`.
- **Themes** from Open VSX, with previews painted in the theme's real colours.
- **MCP servers in one screen**, called through the editor's permissions.
- **Gentle AI and Engram built in**: the ODD method, specialised subagents, the
  review tools and a memory your agent keeps, plus message passing between open
  chats. Gentle's agents choose their models from the editor.
- **Sessions** are Pi's own conversations: one list, continued in place; the agent
  can search and read earlier ones. **Tasks** shows subagents at work.
- **PiCode Account and cloud sync (Pro)**: encrypted, bidirectional, per resource.
- **Copilot and Microsoft telemetry removed** from the build, not just disabled.
- **Durable is gone** (ADR-030): PiCode is Pi plus Gentle AI.
- **Two layouts, Agent and Editor**, switched live; in Agent a **Status column**
  (environment, MCPs, changed lines with a one-click review of every change,
  tasks and memory) and a sessions column. See
  [Two Ways of Working](Layouts-Agent-and-Editor).
- **13 languages** across the editor, the setup, the connector and the palette,
  checked in CI, and a setup that prepares your language ([Languages](Languages)).
- **One Settings window** (2.4.2), like a modern app: *Preferences* (General,
  Editor, Chat and agent, Terminal, Memory, Updates, Accessibility, Keyboard),
  *Account* (Overview with what Pro brings, Cloud sync part by part,
  Connections, Privacy) and *Agent* (Status, Providers and models, Agents,
  Skills, MCP servers, Packages, Tools, Usage limits), with a search box. Every
  button in the editor opens its own page, and VS Code's full list is still
  under *All settings*. Pro can be bought in the app, with a 14-day
  withdrawal button.
- **A theme gallery** (2.4.3) in *Settings › Themes*: installed and Open VSX
  themes as small windows in their own colours, previewed on hover and
  installed in one click. Settings labels now read like other editors', and
  the Editor layout's PiCode panel is the same Status as the Agent layout.
- **pi 1.6** (2.4.2): what pi finds wrong while preparing a chat shows in the
  chat, the thinking picker greys out levels the model refuses, and pi's
  package installs never wait on a password prompt.
- **GitHub and Jira issues (Pro)**: a panel per service in Status, a viewer with a
  real Jira board (drag cards, edit fields) and *Fix with PiCode*. The tokens live on
  the server, never in the editor.
- **An interactive What's New** window, a new *About* window, and an **Import**
  window for pi and VS Code.
- **Status your way**: fold or hide its sections, a *Context* section showing
  where the conversation's room goes, a plan-limits ring beside the chat, and
  your workspace's projects in the sessions column.
- **From VS Code 1.145 / 1.146**: the multi-file diff's file list, `!` exceptions
  in hidden files and search, up to 5,000 problems per file and terminal dialogs
  in front of the editor.
- **pi drives the built-in browser** and ships with PiCode's own *web-preview*
  skill, so it checks its web changes on its own ([Pi Inside](Pi-Inside#the-built-in-browser)).
- **Icons that come alive** (3.1.11): point at an icon in Settings, the top
  bar, the side tabs, the sessions column, Status or the chat and it plays its
  own little scene, in both layouts. *Playful animations* in *Settings ›
  Accessibility* keeps them still, and the chat box is roomier, with bigger
  buttons.
- **Safer by default**: sign-ins are bound to each attempt and full updates are signed. Every folder opens as trusted, so the agent loads its configuration without a trust prompt.

## In progress

1. **An agent-host class joining session and translation** — the biggest single
   piece; with it Pi answers through the editor's multi-agent host natively.
2. **Registering that host and switching off the other agents** — Pi as the
   *only* agent of the editor; it follows the item above.
3. **Skills that live inside Pi packages** — discovery shows their agents but not
   their skills yet.
4. **Recovering the old panel's extras** in the core chat: Pi statistics and
   commands.

## Planned

- **Code signing** for Windows builds, through the SignPath Foundation.
- **Agent layout parity**: a browser tab in the right bar, accept / discard per
  file in the review, a *Create PR* button, a top bar with the session's title.
- **The editor's command sandbox for pi's own commands.**
- **Memory that travels with the profile** (Engram's store is machine-bound today).

## Decided against (do not propose)

- A PiCode-owned panel, tab or settings page — the surface is the editor.
- Writing into the machine's Pi: no configuration, credentials or sessions; one
  direction, inwards.
- Reimplementing providers, OAuth, skills or the orchestrator — Pi and Gentle AI
  already bring them.
- Duplicating a Pi setting in the editor.
- Marking something done because it compiles.

## Known limitations

- Windows binaries are **not code-signed yet**, so SmartScreen warns on first run.
- **Linux, macOS and ARM** are not supported: PiCode builds for Windows x64 only.
- Only the **portable** build receives small updates; the installed one updates
  with its installer.
- Interactive surfaces have **no automated coverage**; every *decision* behind
  them is tested, clicks are checked by hand.
- A theme that exists **only** on the Microsoft Marketplace cannot install (Open
  VSX is the licensed gallery).
- The built-in Pi runtime is large (hundreds of MB): the first install takes time
  and space.

---
The defects found on the way, including by independent review passes, are not hidden;
each has its record in the
[decision records](https://github.com/Tomas-Platero/PiCode/blob/master/docs/DECISIONS.md).
