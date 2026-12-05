# 🧩 Two Ways of Working: Agent and Editor

PiCode lays the **same editor** out in two ways. Pick the one that fits how
you work and switch whenever you like — it changes at once, no restart.
It is not a second window: *Agent* is the editor with its columns moved.

| | 💻 **Editor** | 🤖 **Agent** *(new in 1.0)* |
| --- | --- | --- |
| Feels like | The VS Code you know | An agent app: the conversation first |
| In the middle | Your code | The chat |
| On the left | Files, in the activity bar | Your sessions, in a column of their own |
| On the right | The chat | A review bar: Status, files, search, source control, terminal |
| Activity bar and status bar | Yes | No |
| Default | ✅ The program's default, so an update never moves anything | Marked by default in the first-run setup, with a *New* tag |

## 🔀 Switching

Any of these, any time:

- **The first-run setup**, step *Layout* ("How you work"): each layout is drawn
  with its zones named.
- **The Agent / Editor switch** at the top right of the window: the robot for
  Agent and `</>` for Editor, with the layout in use lit up (since 2.4.0).
- **Settings → General → Layout** (Ctrl+,).
- **Command Palette** → *PiCode: Switch Layout (Agent / Editor)*.

**Each window has its own layout** (since 3.0.2). With two PiCode windows
open, one can be in Agent and the other in Editor: switching one leaves the
other as it is. Each folder remembers its layout, and a new window opens in
the one you picked last (the `picode.appearance.layout` setting holds that
choice). Two windows on the same folder share it.

If something is left out of place after switching,
**PiCode: Reset Layout to Default** puts every part where VS Code has it by
default.

## 🧭 Status in both layouts

The Agent layout shows **Status** as a column beside the review bar. Since 2.4.3
the Editor layout shows the same Status as PiCode's panel in the activity bar:
environment, MCP servers, changes, tasks, GitHub and Jira issues and memory,
with the same *Show or Hide Status Sections* picker.

## 🤖 The Agent layout

### The left column — your sessions

- **New session**, **Search** and **Customization** as plain text rows.
  *Search* opens a window in the centre with the sessions that need your
  attention, the recent ones and a few actions; *Customization* opens the
  Settings window on the agent's own pages (agents, skills, MCP servers,
  packages, tools).
- The open project's name, with refresh and filter, and your sessions
  grouped by date.
- At the bottom: your account (avatar, name and plan) and the gear.
- From the keyboard, Ctrl+P → *Go to Session* (or type `session `) reopens
  any conversation, in both layouts. In Agent, that list leaves out debugging,
  tasks and quick chat, which stay a prefix away.

### The centre — the chat

The chat takes the middle. Open a file and it sits beside the chat, the two
sharing the room; close it and the chat gets the room back.

### The right — the review bar

The tabs along its top row are the Explorer, Search, Source Control, the
Terminal, Run and Debug, and Extensions. *Problems*, *Output* and the *Debug
Console* are not in that row: they open with their usual shortcuts
(`Ctrl+Shift+M`, `Ctrl+Shift+U`) and come back with a right click on the row.

#### The Status column

When the bar is **600 px or wider** it splits in two: **Status** next to the
chat, and the bar's own view (the files, say) beside it. Narrower, Status is
just another tab at the start of the row — **a column or a tab, never both**.
If Status was the tab you had open, it is the one that comes back when you
narrow the bar again.

Status answers "what is going on?" without asking the chat:

| Section | What it shows |
| --- | --- |
| **Environment** | This computer (or the remote), the open folder and the branch |
| **Context** | How full the conversation's context is |
| **MCPs** | Your agent's MCP servers, with **Sign in** where one needs it |
| **Changes** | The lines added and removed since your last commit (`+N −M`) and a **Review** button |
| **Tasks** | What the chat has running and what finished: click an agent to follow what it did, a job to open what it prints |
| **Memory** | What your memory holds for the open folders, its search, a check and an update when the engine has a new version |

It shows what it knows at once and fills in the rest when pi answers, so
opening it never leaves an empty box.

#### Reviewing every change

Click the `+N −M` (or **Review**): a **Changes** tab opens with every changed
file and its diff, each file with its own `+N −M`, and the right bar narrows to
one column with Status in it. Close the tab and the bar gets its width back.
New files count: every line of one is an added line.

### The first time

The first time a workspace enters Agent the columns are arranged once: sessions
on the left, the right bar narrow with **only Status** open, and the chat and
the Welcome page sharing the rest half and half. After that nothing is moved:
what you leave is what you get at the next start. The Welcome page opens by
itself until you close it once.

## 🛠️ What Agent does under the hood

It uses the editor's own settings — floating panels, the side bar on the
right, the icons at the top, no status bar — and moves views: the chat to the
panel (docked on the left), the terminal and its siblings to the right bar and
the sessions to the secondary side bar. All of it applies to that window
only: your own settings and the other windows are left alone, and *Editor*
hands the window back exactly as it was.

## 🚧 Not in Agent yet

Features other agent apps have that PiCode's Agent layout does not, listed in
the open:

- A browser tab in the right bar (the built-in browser opens as an editor).
- Accept / discard per file in the change review.
- A **Create PR** button beside the changed lines.
- Sessions grouped by project.
- A top bar with the session's title.
- A plan tab.

---
Next: [First Run and the Wizard](First-Run-and-the-Wizard) ·
[Languages](Languages)
