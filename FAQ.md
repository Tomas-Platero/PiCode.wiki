# ❓ FAQ

The questions that come up most, answered in one place. For problems,
see [Troubleshooting](Troubleshooting).

## 💰 Is PiCode free?

Yes. The editor is free, open source (MIT) and complete: no feature is
held back, and it works fully offline with your own provider keys.
The paid part is **cloud sync (Pro)** of your profile — your settings,
extensions and the Pi configuration travelling between machines. The
account itself is free. See
[Cloud Sync](Cloud-Sync).

## 🔑 Do I need an API key?

Not necessarily. Pi knows how to connect dozens of providers, and several of
them sign in with a subscription you already pay for (ChatGPT, Claude
Pro/Max, Copilot, Google AI Ultra, Grok, Kimi, Meta, OpenRouter, Radius). The rest are
key-based, and you can also declare any OpenAI-compatible endpoint with
your own base URL. See [Pi Inside](Pi-Inside).

## 📶 Does it work offline?

Yes. PiCode itself never needs a server. The agent needs whatever
provider you connected — a local model endpoint counts as offline.

## 🗃️ Where does my data live? Can I move it?

Everything is inside the `data/` folder next to the executable: user
data, extensions, sessions, the Pi profile and your settings.
**Nothing is written to `%APPDATA%`.** Copy `data/` and
your whole setup moves; delete it and you get a clean PiCode.

## 🖥️ Which systems are supported?

Windows x64 only today. Linux, macOS and ARM are not supported.

## 🧬 Is this VS Code? Can I install Marketplace extensions?

It is built from the VS Code source, rebranded. Extensions install from
**Open VSX**, because the Microsoft Marketplace terms do not license
third-party builds to use their gallery. A theme or extension that
exists only on the Microsoft Marketplace cannot be installed here.

PiCode has its own **Extensions** page (since 4.0.7): *Discover* to browse
by category and install in one click, *Installed* for what you have, and
*Updates* for new versions with *Update all*. In the Agent layout it is
under *Customization*; in the Editor layout, the *Extensions* icon on the
left.

## 🔄 How do I update PiCode?

The editor checks for updates by itself and offers one when it
appears. Small fixes arrive as a small, verified download; see
[Updates and Hotfixes](Updates-and-Hotfixes). Nothing is ever replaced
without you restarting.

## 🧠 Does my agent remember things?

Yes: Engram, built in, keeps what matters between conversations. Its store is
`~/.engram` on your machine, shared with other agents that use Engram. Whenever
PiCode searches, reads or saves its memory, the chat shows it as a row with a 🧠
(since 3.1.16). See [Gentle AI and ODD](Gentle-AI-and-ODD).

## 🕵️ Does PiCode send my code anywhere?

No. PiCode adds no telemetry and no Microsoft service. Your code goes
only to the model provider you connected, which is the normal behaviour
of any AI assistant. Credentials stay in PiCode's own profile;
`auth.json` is never uploaded. The only other traffic is the update check,
signing in to your PiCode Account, and cloud sync if you have Pro.

The update check carries anonymous counts (PiCode version, system, and whether
it was used today, this week or this month). They follow one switch, **Help improve
PiCode**: in the setup's last step and in **Settings › Account › Privacy**.
Turn it off and nothing countable is sent. Since 3.0.3 the bundled pi sends no
install notice of its own.

## 🐛 How do I report a bug?

Open an issue from the repository's **Issues** tab and pick the right
form — a bug, a build failure, a feature request or a question. For
anything that could be a **security** problem, use the private
[security advisory form][adv] instead.

[adv]: https://github.com/Tomas-Platero/PiCode/security/advisories/new

## 🤝 Can I contribute?

Yes. Every change lands through a pull request — direct pushes to the
branches are disabled, including for the maintainer. Start with
[Building PiCode](Building-PiCode), then read
[CONTRIBUTING.md][contrib].

[contrib]: https://github.com/Tomas-Platero/PiCode/blob/master/CONTRIBUTING.md

## 🧩 What are pi, Gentle AI and ODD?

- **pi** is the coding agent: the loop, the tools, the providers.
- **Gentle AI** is the harness above it: skills, subagents and the review
  discipline, with **Engram** as its memory.
- **ODD** (Organic Driven Development) is Gentle AI's default workflow.

See [Pi Inside](Pi-Inside) and
[Gentle AI and ODD](Gentle-AI-and-ODD).

## 🤖 How do I switch between Agent and Editor?

With the **robot button** at the top right, **Settings → Workbench →
Appearance**, or **PiCode: Switch Layout (Agent / Editor)** in the Command
Palette. It changes at once and nothing restarts. *Editor* is the VS Code you
know; *Agent* puts your sessions on the left, the chat in the middle and a
review bar on the right. See [Two Ways of Working](Layouts-Agent-and-Editor).

## 🌍 How do I change PiCode's language?

Command Palette → **Configure Display Language**, pick one of the 13 (or
English) and restart. The first-run setup already does it for your computer's
language. See [Languages](Languages).

## 🧭 What is the Status column?

In the Agent layout it is the column next to the chat that shows where the
agent works, how full its context is, your MCP servers, the lines you changed,
its tasks and what your memory holds. It is a column when the right bar is wide
and a tab when it is narrow — never both.

---
Still stuck? [Troubleshooting](Troubleshooting) ·
[Open a question][question]

[question]: https://github.com/Tomas-Platero/PiCode/issues/new?template=question.yml
