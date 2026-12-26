# Gentle AI and ODD

Gentle AI is the **Harness**: the layer that organizes how the agent works —
memory, skills, subagent workflows, review discipline. It is a set of Pi
packages, never a reimplementation, and PiCode's job is to show it in the
editor. Made by [Gentleman Programming](https://github.com/Gentleman-Programming).

## What comes with the editor

PiCode runs on Gentle AI and Engram out of the box — nothing to install:

- **`gentle-pi`** (pinned) — the Pi package that brings the method, the
  specialised subagents, the skills and the review tools. PiCode leaves out its
  own terminal extras (banner, sounds, shell, statistics): the editor is the
  surface.
- **`gentle-engram`** (pinned) and the **Engram** program — the memory your
  agent keeps between conversations. Typing `engram` in the integrated terminal
  works.
- **Messages between chats** — `gentle-pi` lets open chats message each other, and asks your permission before sending. The chat that receives a message shows it, with its answer.
- **`pi-web-access`** (pinned) — lets the agents search the web and read pages, with no keys to set up.
- **Context7** — up-to-date documentation for libraries and frameworks, added once to your MCP servers. Remove it and it stays removed.
- Two of Gentle AI's skills that `gentle-pi` does not bring: **Go testing** and **issue triage**.

Pins mean a fresh install runs exactly the versions PiCode was verified with.
A pin is a **minimum**, not a ceiling: you can update any of them from the
app whenever you like (see below).
Telemetry is switched off, and the packages keep their data in PiCode's
profile, never in a Pi that happens to be on your machine.

## 📌 How Gentle AI stays up to date

Pinned does not mean frozen. When Gentleman Programming publishes a new
`gentle-pi`, `gentle-engram`, `pi-web-access` or Engram, it reaches you in three
steps:

1. **🤖 PiCode's bot picks it up.** Once a day it looks for a new stable
   release that has been out for **at least 24 hours** (a broken release is
   usually pulled within hours) and that its author has marked as the official
   one — a `candidate` or `next` build is never taken. It compares the new
   package with the pinned one:
   - **✅ Safe** — nothing in it needs a person: the pin moves on its own once
     PiCode's tests pass.
   - **🔎 Needs a look** — it waits for review, with the reason written down:
     a major version jump, a new extension Pi would load (a terminal-only one
     has to be left out of the editor), changed install scripts, new
     dependencies, or a Pi version PiCode does not ship. **The Engram program
     always waits**: its memory store (`~/.engram`) is shared with every other
     agent on your machine, and a new engine may convert it.
2. **🚀 It ships in the next PiCode release.** Package updates fit in a small
   [hotfix](Updates-and-Hotfixes); a new Engram program always comes in a full
   release.
3. **⏱️ The editor offers it.** A Hotfix is offered **6 hours** after it is
   published; a Minor update or a full Release, **5 days** after. When you
   update PiCode, your profile gets the new exact versions before Pi loads
   anything.

So the earliest a new Gentle AI release can reach you is about **30 hours**
after it is published (24 h + 6 h), plus however long until the next PiCode
release.

### ⚡ Or update it yourself, now

*In the PiCode release after 0.6.0.* You do not have to wait for PiCode:
**Status → Updates** (and the update notice in the status bar) lists Pi, its
packages, `gentle-pi`, `gentle-engram`, `pi-web-access` and the memory engine,
each with its current and its new version, and one **Update** takes them all.
Each package also has **Update** on its row in the Packages page.

- What you update stays: a later PiCode only ever moves a package **up** to its
  own minimum, never back down.
- A new memory engine is checked against its release's checksums and starts the
  next time you open PiCode. If a later PiCode ships a newer engine than yours,
  PiCode's is used.
- This way takes the author's latest release straight away, with no 24-hour
  wait and no review. It may bring features the editor does not show yet; its
  fixes reach you all the same.

## Memory (Engram)

- The store lives in `~/.engram`, **on your machine and shared with any other
  agent that uses Engram**. If one already exists it is reused as it is; if not,
  it is created. PiCode never moves, migrates or overwrites it.
- Because it belongs to the machine, **it does not travel with your cloud
  profile**.
- If an Engram is already serving, PiCode attaches to it instead of starting a
  second one. The Engram that PiCode started is shut down when the last PiCode
  window closes; one that was already running is never touched.
- The editor shows what Engram's own terminal view shows — projects, memories,
  search, detail, conflicts and a health check — on the surfaces the editor
  already has, with no panel of its own.

Gentle's agents choose their models from the editor: `/gentle:models`, or the
status view.

## ODD — the default workflow

**Organic Driven Development** is Gentle AI's method, and PiCode's sessions
run it by default. Short form:

1. **Authorize** — clarify what is actually being asked; read-only requests
   stay read-only.
2. **Explore** — existing code and requirements before proposing.
3. **Resolve uncertainty** — one focused question only for a real product
   decision; research only for a named gap.
4. **Classify** — small work stays small; substantial work gets tracked.
5. **Track before the first write** — a visible task list.
6. **Implement task by task** — delegate to subagents when the work crosses
   set triggers, commit each work unit, close each task with observed evidence.
7. **Close** — report what is verified, what failed, what remains.

**SDD/OpenSpec is a branch inside ODD**, entered only by explicit request:
proposal → spec → design → tasks → apply → verify → archive, with phase agents
and artifacts. In owner-facing text, "SDD" is never the name of the whole
method — ODD is.

The project's own record shows the loop: the reasons behind every non-trivial change
live in the [decision records](https://github.com/Tomas-Platero/PiCode/blob/master/docs/DECISIONS.md),
with observed checks and the defects found by independent review passes.

## Agent profiles (since 2.4.0)

gentle-pi keeps **agent profiles**: which model each agent uses, with backup
models for when one fails. PiCode shows and edits them in the editor, through
gentle-pi itself (the same files, `gentle-ai/profiles.json` and
`profile-fallbacks.json`):

- **Settings › Agents › Profiles** (since 2.4.4; before, *Providers and models › Gentle AI*): create, rename, edit and make a profile the
  default; edit each agent's backup models.
- **The chat** shows the profile in use when there is more than one; click it
  to switch, for every new chat or **only for this chat**.
- **A project** can pin a profile (on this computer only, or in the repository
  for everyone): its new chats start with it, main agent included.
- **Each editor profile** can name its agent profile (`picode.agents.profile`),
  applied when you switch to that editor profile.

Order of precedence: this chat → the project → the editor profile → the
default. Profiles travel with [Cloud Sync](Cloud-Sync).

## How the editor shows it

- **Agent Customizations**: the core's discovery table was extended with Pi's
  paths, so Gentle AI's subagents appear in the editor because the host
  discovers them on disk — not because a PiCode panel reads them.
  (Open: skills that live *inside* packages are not discovered yet.)
- **Tasks** shows what gentle-pi's subagents are doing — running now, and the
  last ones that finished.
- **In the chat** (3.1.7), the agents an answer launches share one card: each
  row says what the agent is doing in plain words and for how long, and the
  card opens Tasks for the full detail. A turn pi runs on its own after a
  background job shows as a quiet line across the conversation, not as a
  message of yours, and Sessions marks the conversations still at work.
- **Review discipline**: gentle-pi carries a native review lifecycle (RDD —
  receipt-driven development) whose switch belongs to the user; PiCode exposes
  its state where the rest of the editor reads state, and writes no policy of
  its own about it.

## What PiCode does NOT do

- No panel, no tab, no custom settings page for Gentle AI (product rule:
  surfaces belong to the editor).
- No reimplementation of skills loading, subagent definitions, or the
  orchestrator.
- No second copy of Gentle AI state — one datum, once.
- One system for subagents and one memory: packages that do the same job
  (other subagent runners, other memory packages) are left behind on import
  and switched off in the profile.

---
Related: [Pi Inside](Pi-Inside) · [Architecture](Architecture)
