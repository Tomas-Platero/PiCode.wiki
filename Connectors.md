# 🔌 Connectors

The **Connectors** page links PiCode's agent to the apps you already use, such as
Notion, Linear, Todoist or Sentry. Once an app is connected, you ask for things in
the chat and the agent reads and updates that app with your account.

## Where it is

- In the **Agent** layout, in the sessions column.
- In the *Editor* layout, with the plug icon on the left, below Extensions, or
  from the *View* menu (since 5.1.5).
- In any layout, with *Show Connectors* in the Command Palette.

Apps are grouped by what they do (productivity, files, development, design…),
with a search box and filters, including *Connected*.

## Connecting an app

1. **Install** adds the app.
2. **Sign in** on its card opens the app's own sign-in page in your browser.
   The sign-in stays on your computer, in PiCode's profile.

The agent asks before it deletes, sends or publishes anything in an app.

## On your phone

Since PiCode 5.1.6, the PiCode Mobile app (1.2 or later) shows your apps and whether
any needs you to sign in again. With Pro, you can also attach up to three GitHub or
Jira issues to a message.

You still install apps and sign in on the computer. A chat started on the phone
cannot use the connected apps yet.

## Coming soon

Some apps need PiCode to be approved by the service first. Until then their card
shows **Coming soon** and has no button. Today that is the Google apps and
Asana.

## GitHub and Jira (Pro)

GitHub and Jira are cards in Connectors too, marked **Pro**. Connecting them
shows the issues of the project you have open, and any issue can be sent to the
chat. Without Pro the cards offer *Upgrade to Pro*. They used to live in
*Account › Connections*, which is gone; old links open Connectors.

## Where the list comes from

The main list lives in the public
[picode-plugin](https://github.com/Tomas-Platero/picode-plugin) repository and
is downloaded when the page opens, so new apps reach you without a PiCode
update.

---
Next: [Pi Inside](Pi-Inside) · [Cloud Sync](Cloud-Sync)
