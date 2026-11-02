# 🔧 Troubleshooting

Start here when something does not work. If the answer is not below,
open a [question][question] or a [bug report][bug].

## 🧾 First: find the log

In a portable install the log lives under `data/user-data/logs/`, in the
newest folder. Paste the **first** error, not the last — the last one is
usually just a consequence.

## 🪟 Windows warns on first run

The binaries are not code-signed yet, so SmartScreen warns once. Verify the
`SHA256SUMS.txt` that ships with the release, then choose
*More info → Run anyway*. That is expected, not tampering.

## 😶 The agent has no model to answer with

No provider is connected yet. Run **PiCode: Set up PiCode** (or open
settings → PiCode → Providers), connect a provider and pick a default
model. See [Pi Inside](Pi-Inside).

## 🔐 A provider sign-in fails

- The OAuth flows belong to Pi, and PiCode shows Pi's own dialogs. If a
  browser does not come back, retry from **PiCode: Set up PiCode**.
- On Windows, the Anthropic login falls back to a free loopback port
  when its usual port is taken by Hyper-V or WSL. Nothing to configure.
- A key-based provider: check the key is in PiCode's own profile and not
  only in an environment variable of another shell.

## 🧩 An MCP server will not connect

- Check the server's own command and arguments first — PiCode bridges
  editor MCP tools to pi, it does not replace the server.
- A server that needs a sign-in asks for it in the MCP page. Sign in
  there; the credential is stored in PiCode's profile.
- Toggle the server off and on to rebuild the session after editing it.

## 🎨 A theme will not install

It probably exists only on the Microsoft Marketplace. PiCode installs
from **Open VSX**. Try the theme's Open VSX listing, or pick another in
the gallery.

## ⬆️ No update is offered

- Use **Help → Check for Updates**.
- A newer release exists only if it was published on **your channel**: a
  stable editor does not see a beta.
- After a release, give it a few minutes: the update feed has to be live
  before editors can see it.
- If a small update cannot be applied, the editor falls back to the full
  release by itself; see [Updates and Hotfixes](Updates-and-Hotfixes).
- If a new version did not start, the previous one comes back on its own,
  with your profile.

## 🧱 The build fails

- **`MSB8040`** — the Visual Studio **Spectre** libraries are missing.
- **Out of memory while packing** — packing asks for more than 6 GB of
  heap. On an 8 GB machine use
  `NODE_OPTIONS="--max-old-space-size=5632"`.
- **`node --version` does not match `.nvmrc`** — the build expects the
  pinned Node version.
- **Run `./build/build.sh -o` first** — it checks the tree in seconds and
  compiles nothing, which rules out most of the guesswork.

The full dependency list and the build traps are in
[Building PiCode](Building-PiCode) and
[CI and Releases](CI-and-Releases).

## ♻️ Everything is broken: start clean

Your configuration lives in one folder. Move `data/` aside (do not
delete it yet) and reopen PiCode — a fresh `data/` is created. Put the
old folder back to restore your setup.

## 🧩 The layout looks mixed up after switching

Run **PiCode: Reset Layout to Default** from the Command Palette: it puts the
chat, the terminal and every other view where VS Code has them by default and
brings back the activity bar and the status bar. Then switch to *Agent* again if
you want it. See [Two Ways of Working](Layouts-Agent-and-Editor).

## 🌍 The editor did not switch to my language

- **No network during the setup**: the language pack could not be downloaded.
  Use **Configure Display Language** once you are online.
- **Your language is not one of the 13**: install Microsoft's language pack for
  it from the Extensions view.
- You opened the setup again later: the editor *offers* the switch with VS
  Code's prompt (*Change Language and Restart*) instead of doing it.

See [Languages](Languages).

## 🆘 Still stuck?

- **A question**: [open a question][question].
- **A bug**: [open a bug report][bug].
- **A security problem**: use the private
  [security advisory form][adv] — never a public issue.

[question]: https://github.com/Tomas-Platero/PiCode/issues/new?template=question.yml
[bug]: https://github.com/Tomas-Platero/PiCode/issues/new?template=bug_report.yml
[adv]: https://github.com/Tomas-Platero/PiCode/security/advisories/new
