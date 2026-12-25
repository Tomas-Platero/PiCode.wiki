# 🪄 First Run and the Wizard

Since 5.1, the setup runs **inside PiCode**: the editor opens behind it, covered,
and each choice is applied as you make it, so when you finish you can start
working without a restart. No terminal step is needed to reach a working agent.
It comes back with *Set Up PiCode* on the Welcome page, and as an update screen
when a new major version changes what it asks.

## The steps (since 3.2.0)

PiCode goes through the steps with you and explains each one. Every step can be
skipped, *Leave the rest as it comes* finishes at once, and each choice is an
ordinary setting you can change later. The list on the left uses colours: green
for what you chose, violet for what came ready, red for what you haven't opened.

1. **Account.** Sign in or sign up (free, with email, Google or GitHub). With
   **Pro** you can bring your settings, agents and extensions back from the
   cloud, and PiCode then shows only the steps that are still missing. If the
   computer already has work of its own, it asks which side to keep. You can
   also import from your own agent or from VS Code, with no account at all.
   The window opens in your computer's language; see [Languages](Languages).
2. **Layout.** **Agent** (marked by default) or **Editor**. Each is drawn with
   its zones named; see [Two Ways of Working](Layouts-Agent-and-Editor).
3. **Agent.** *Provider*: sign in with a subscription (ChatGPT, Claude,
   Copilot…) or add an API key. *Model*: every model you have connected, in a
   table you can search, filter and sort.
4. **Gentle AI.** *How they work*: the agents' tone, how much they ask before
   acting, and whether they may keep working in the background. *Memory*: what
   they remember between chats.
5. **About you.** How you'd like PiCode to answer, in your own words. It is the
   same text as *Settings › Agent › Instructions*.
6. **Add-ons.** Two galleries: agent packages and editor extensions. What you
   pick installs when the editor opens.
7. **Look.** A theme, the text size and reduced motion.
8. **Phone.** Pair the PiCode Mobile app with a QR and a one-time code. It is
   optional and stays off until you turn it on.
9. **Ready.** A summary that says what is left, where to start, and the
   **Privacy** card with the *Help improve PiCode* switch.

If the chat still needs a provider or a model, a card above the chat box says
so until both are there.

Importing an existing external profile is offered with counts — what would
come in: packages, connections, skills and conversations.
**Credential import is unchecked by default** and asks for its own
confirmation.

## Your language

The first time, PiCode starts in your computer's language before any window
opens, so the setup and the editor behind it already speak it. Choosing another
language in the setup is the only choice that needs a restart. All of it is in
[Languages](Languages).

## After the wizard

- The editor's Chat is the surface: open it and ask.
- PiCode's settings live in one *Settings* window, in five groups (General,
  Code, Agent, Models & tools and Account). The editor's own tree is still there
  as *All settings*.
- The **Connectors** page connects the agent to your apps; see
  [Connectors](Connectors).
- Everything the wizard wrote lives in `data/`. That folder is what
  cloud sync (Pro) moves between machines as one unit.

---
Next: [Pi Inside](Pi-Inside) ·
[Gentle AI and ODD](Gentle-AI-and-ODD)
