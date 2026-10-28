# 🪄 First Run and the Wizard

The first launch opens a **setup window of its own, before the editor
exists**: no terminal step is needed to reach a working agent. The same
window comes back as `PiCode: Set up PiCode` from the Command Palette, and as an
update screen when a new major version changes what it asks.

## The steps

Every step can be skipped, and each choice is an ordinary setting you can
change later.

1. **Welcome.** Optionally sign in to your PiCode Account (used for cloud
   sync). Skip it and everything keeps working locally.
2. **Agent.** Which pi answers:
   - **Built-in pi** (recommended): installed by PiCode, with its profile
     inside PiCode's `data/`. Updated from the editor — nobody installs or
     configures anything by hand.
   - **Your installed pi**: connect to a pi that already lives on your
     machine, to use its data where it is. PiCode never writes to it.
3. **Model.** Sign in with a subscription (ChatGPT, Claude, Copilot, Grok,
   Kimi, Meta, OpenRouter…) or declare a compatible endpoint with an API
   key, then choose the default model. The sign-in flows are Pi's own.
4. **Theme.** A gallery that paints every card in the theme's own colours;
   more themes install from the editor.
5. **Extras.** A few optional switches.
6. **Ready.** You are in.

Importing an existing external profile is offered with counts — what would
come in: packages, connections, skills and conversations.
**Credential import is unchecked by default** and asks for its own
confirmation.

## After the wizard

- The editor's Chat is the surface: open it and ask.
- PiCode's settings live in the editor's own Settings tree, under the
  PiCode node. There is no separate PiCode settings page, by design.
- Everything the wizard wrote lives in `data/`. That folder is what
  cloud sync (Pro) moves between machines as one unit.

---
Next: [Pi Inside](Pi-Inside) ·
[Gentle AI and ODD](Gentle-AI-and-ODD)
