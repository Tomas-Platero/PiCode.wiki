# 🪄 First Run and the Wizard

The first launch opens a **setup window of its own, before the editor
exists**: no terminal step is needed to reach a working agent. The same
window comes back as `PiCode: Set up PiCode` from the Command Palette, and as an
update screen when a new major version changes what it asks.

## The steps

Every step can be skipped, and each choice is an ordinary setting you can
change later.

1. **Welcome.** The window opens in **your computer's language** (the flag
   list at the bottom left changes it) and, while you go through the steps,
   gets that language ready for the editor — see [Languages](Languages).
   The account card is where you sign in or sign up: the account is free
   (email, Google or GitHub), **Pro** adds cloud sync, and the plans are one
   click away. Skip it and everything keeps working locally.
2. **Layout.** *How you work*: **Agent** (marked by default, with a *New* tag)
   or **Editor**. Each is drawn with its zones named; see
   [Two Ways of Working](Layouts-Agent-and-Editor).
3. **Agent.** Which pi answers:
   - **Built-in pi** (recommended): installed by PiCode, with its profile
     inside PiCode's `data/`. Updated from the editor — nobody installs or
     configures anything by hand.
   - **Your installed pi**: connect to a pi that already lives on your
     machine, to use its data where it is. PiCode never writes to it.
4. **Model.** Sign in with a subscription (ChatGPT, Claude, Copilot, Grok,
   Kimi, Meta, OpenRouter…) or declare a compatible endpoint with an API
   key, then choose the default model. The sign-in flows are Pi's own.
5. **Look.** A gallery that paints every card in the theme's own colours;
   more themes install from the editor.
6. **Extras.** A few optional switches, how much of your project travels with
   each message, and Gentle AI's tone and permissions.
7. **Ready.** A summary, where to start (a folder, a clone, or a blank
   window) and the **Privacy** card: the *Help improve PiCode* switch, on by
   default, saved when you finish. Someone who updates without seeing the
   setup is asked once in the editor.

The page keeps its place when you choose something, so choosing never throws
you back to the top of a step.

Importing an existing external profile is offered with counts — what would
come in: packages, connections, skills and conversations.
**Credential import is unchecked by default** and asks for its own
confirmation.

## Your language

The editor's language is fixed when the program starts, so the setup cannot
switch it live. It downloads your language pack while you go through the steps;
after the **first** setup the editor installs it and restarts once, already in
your language. If you open the setup again later, the editor offers the switch
instead of doing it. All of it is in [Languages](Languages).

## After the wizard

- The editor's Chat is the surface: open it and ask.
- PiCode's settings live in the editor's own Settings tree, under the
  PiCode node. There is no separate PiCode settings page, by design.
- Everything the wizard wrote lives in `data/`. That folder is what
  cloud sync (Pro) moves between machines as one unit.

---
Next: [Pi Inside](Pi-Inside) ·
[Gentle AI and ODD](Gentle-AI-and-ODD)
