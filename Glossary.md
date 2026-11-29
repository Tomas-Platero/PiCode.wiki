# Glossary

Words this project uses with a fixed meaning. When a term is overloaded
upstream, the PiCode sense is the one below.

| Term | Meaning in PiCode |
| --- | --- |
| **Host** | The agent that executes: **Pi**. PiCode ships an internal one; connecting to an external one is optional. Vocabulary fixed by the owner. |
| **Harness** | The layer organizing work above the host: **Gentle AI** (the pinned `gentle-pi` package). Internal by default. |
| **Pin** | The exact upstream version the tree is verified against: `host/upstream/stable.json` records the VS Code commit the tree descends from. It moves by hand, via a merge — see [Building PiCode](Building-PiCode). |
| **Product identity** | `product.json` at the repository root — the only source of PiCode's product identity (name, URLs and version). The build seals its identity (PiCode or PiCode Dev) into it and puts it back afterwards. |
| **Source tree** | The repository itself — PiCode's own source: the VS Code-derived editor with every PiCode change committed as code. Nothing is downloaded and nothing is applied; a newer VS Code arrives as a merge against this tree. |
| **Portable profile** | The `data/` folder beside the executable: user data, extensions, tmp, and the Pi profile. Disposable; the unit cloud sync (Pro) moves between machines. |
| **Connector** | The built-in core extension `extensions/picode` (compiled by phase 2 of the build): pi's model provider, the `@pi` participant, MCP tools, profile import, themes. Draws no UI of its own — that is the rule. |
| **Agent host** | The core process slot (`src/vs/platform/agentHost/`) where VS Code puts its agents; Pi enters it as an `IAgent` provider. |
| **RPC mode** | The retired way of talking to Pi (`pi --mode rpc`, ADR-003). PiCode now uses Pi's in-process SDK (ADR-014). |
| **Managed runtime** | Pi installed by PiCode into `resources/pi-runtime`, pinned version, invoked as `node …/cli.js` (no `.cmd` shim — CVE-2024-27980 hardening). |
| **ODD** | Organic Driven Development — Gentle AI's default workflow: authorize, explore, resolve uncertainty, classify, track, implement task by task, close. **SDD is a branch inside ODD**, entered by explicit request. |
| **SDD / OpenSpec** | The spec-driven branch: proposal → spec → design → tasks → apply → verify → archive, with phase artifacts and agents. |
| **Engram** | The memory your agent keeps between conversations. Ships with PiCode: the Engram program plus the pinned `gentle-engram` package (`mem_*` tools). Its store is `~/.engram`, shared with other agents on the machine. |
| **Skills / Subagents / Prompt templates** | Pi's extension formats: `SKILL.md` folders, `.md` agent files, `prompts/*.md` (filename becomes `/command`). Discovered from profile and package paths. |
| **Work unit** | One reviewable change: a commit or PR slice a human can hold in their head. The unit of both git and review discipline. |
| **RDD / receipt** | Receipt-Driven Development: Gentle AI's review lifecycle (frozen candidate, lineage, capture, acknowledgement). Its switch belongs to the user; PiCode exposes state, invents no policy. |
| **Open VSX** | The extension gallery this editor may install from; the Microsoft Marketplace is not licensed for third-party builds. |
| **Legacy panel** | The retired webview surface (`extensions/picode-pi-chat`): removed on 2026-09-27. Its replacement is the **native chat modified in the core** (`src/vs/workbench/contrib/chat/**`). |
| **Hotfix / Minor update / Release** | The three labels of an update: only fixes · fixes plus something new · too big for a small zip. See [Updates and Hotfixes](Updates-and-Hotfixes). |
| **Pinned package** | A package PiCode fixes at an exact version (gentle-pi, gentle-engram, pi-intercom, pi-web-access). It moves with PiCode and never shows its own update. |
| **Agent layout** | The way of working that puts the chat in the middle, your sessions in a column on the left and a review bar on the right (activity bar and status bar off). The same editor with its columns moved, not another window. See [Two Ways of Working](Layouts-Agent-and-Editor). |
| **Editor layout** | The VS Code layout everybody knows, and the program's default. |
| **Status column** | In the Agent layout, the panel showing where the agent works, its context, MCP servers, changed lines, tasks and memory. A column on a wide right bar, a tab on a narrow one. |
| **Language pack** | Microsoft's translation of VS Code for one language, from Open VSX. PiCode's own translations are mixed over it. See [Languages](Languages). |

## Two version numbers, on purpose

`product.json` carries two, because they do two jobs:

- **`version`** — the **editor's** number. It keeps the VS Code shape
  so extensions keep installing (today `1.146.x`), and it is what the
  updater compares. The source descends from VS Code `1.135.0`; the
  number is bumped so extension engines that ask for `^1.x` are not
  refused.
- **`picodeVersion`** — **PiCode's** number. It names the release
  (`2.4.0`), its tag and its download file.

What you read in the interface is PiCode's; what the updater compares is
the editor's. VSCodium and Cursor do the same. The full reasoning is in
[`docs/DISENO.md`](https://github.com/Tomas-Platero/PiCode/blob/master/docs/DISENO.md).

Related: [What PiCode Is](What-PiCode-Is) · [Building PiCode](Building-PiCode)
· [Decisions Log](Decisions-Log)
