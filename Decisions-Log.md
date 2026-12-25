# Decisions Log

The ADRs constrain the shape of the product. Full text with context,
consequences, rejected alternatives and **reversal triggers** lives in
[`docs/DECISIONS.md`](https://github.com/Tomas-Platero/PiCode/blob/master/docs/DECISIONS.md).
This is the index, because several decisions look counter-intuitive until you
read the reason.

## ADR-001
**Layered distribution, not a full fork.** A fork means a multi-GB tree, a
30–90 minute cycle per iteration, and a permanent merge burden against
upstream. Consequence accepted: core behaviour upstream does not expose stays
out of reach on the binary path — each patch against source is a maintenance
tax you pay knowingly.

## ADR-002
**VSCodium as the upstream base.** The official Microsoft binaries may not be
redistributed under a modified brand; VSCodium is the MIT community build and
is redistributable. Consequence: we inherit VSCodium's release cadence and
build choices.

## ADR-003
**Pi as a child process over `pi --mode rpc`, not the in-process SDK.** *(Superseded by ADR-014.)* An
extension host it does not control should not share a crash domain with an
agent that owns cwd, file writes and shell. Gains: process isolation, version
independence, protocol parity with CLI users. Cost: PiCode owns spawn, framing
and correlation. The SDK remains valid for a future embedded mode (and arrived
as an opt-in transport).

## ADR-004
**Windows first for the MVP.** The development machine is Windows; one
platform validated before paying for multi-OS CI. Linux and macOS support were later dropped:
PiCode builds for Windows only.

## ADR-005
**Strict LF-only framing in the RPC client; `readline` is banned from the
protocol path.** `U+2028`/`U+2029` are legal inside JSON strings and Node's
`readline` splits on them — using it would corrupt records. Cost: hand-written
framing, which we own and test.

## ADR-006
**The RPC client forwards payloads after the discriminant check, without
re-validating fields.** The authoritative schema lives in Pi; a second schema
would drift. The risk is bounded at the render boundary: webviews use
`textContent`, never `innerHTML` with untrusted strings.

## ADR-007
**Models are addressed as `provider` + `modelId`, not a single string** — a
corrected assumption: the initial design said `{"model": id}`; the real Pi
schema said otherwise. Kept as the concrete example of the project's rule:
plans die against measured evidence, and the death gets written down.

## ADR-008
**Layer on a stock VSCodium without compiling** — brand via a user-level
`product.json` overlay. *Partially superseded by ADR-011* (PiCode now owns the
tree and compiles from source). The fork path was **deferred with named
trigger conditions**, and those conditions arrived; this ADR is why the deferral
was reasonable at the time.

## ADR-009
**The Pi panel is opt-in, never auto-opened.** A panel that opens itself on
startup steals focus and makes every session begin with something the user did
not ask for. Verified property of the shipped manifest, not a plan.

## ADR-010
**Pin and ship Pi and Gentle AI; never run whatever is on PATH.** Unpinned
means every user runs a different agent, bug reports describe an unknown
version, and integration drift is silent. The pin is owned deliberately: Pi
releases get tested, then the pin moves. `picode.pi.executablePath` keeps the
user's escape hatch.

## ADR-011
**Own the editor tree; delete product keys instead of overriding them.** The
overlay merge can restate a key but never remove one — so Copilot's fourteen
endpoints could not be extirpated by the old path. The tree is owned: the
product is modified by a data delta, the build is compiled from pinned source,
and the in-product updater was first switched off so it could never silently
replace a patched tree (it has since been turned back on against PiCode's own
signed feeds, ADR-015 and ADR-034). Two limits made explicit by running the result: a residual
Copilot default survives in minified core (the effective switch is
`chat.disableAIFeatures`), and keys core iterates must be empty arrays, not
absent.

## ADR-012
**Product copy is English; other languages are language packs.** Mixed-language
dialogs were measured, not styled: the platform appends its own English suffix
to our Spanish prompts and no extension can translate it. The Spanish language
pack works but paints the whole editor, which is not this product's decision to
make for its users. The owner's correction of 2026-09-25 is quoted verbatim in
`AGENTS.md`; the reversal trigger is a world where packs cannot be built.

## ADR-013
**PiCode owns and compiles its editor source in-repository.** The tree is the
product; there is nothing to download and nothing to patch.

## ADR-014
**Pi is integrated through its in-process SDK, not `pi --mode rpc`.** The chat,
its tools and its events run inside the connector; the CLI covers only package
management. Supersedes ADR-003, 005 and 006.

## ADR-015
**Three release channels, one branch each, with the feed beside the channel.** A
beta can never receive a stable release by mistake. *Superseded by ADR-048.*

## ADR-016
**The declared product version may lead the tree's upstream base.** The editor
reports `1.142.x` so extensions that require it keep installing, while the
source descends from VS Code `1.135.0`.

## ADR-017
**Cloud sync is a Pro feature; the free plan is an account, not storage.**

## ADR-018 – 021
**Durable as the chat's backend.** Written when the long-running agent was part
of the product; **superseded by ADR-030**, kept as history. ADR-019 survives:
the editor's context travels with every chat turn.

## ADR-022
**Engram is the product's memory.** Its first half (gentle-engram stays out) was
reversed by ADR-031; the store in `~/.engram` is unchanged.

## ADR-023
**The setup is a window of its own, before the workbench exists.**

## ADR-024 – 028
**Look and surfaces:** outline icons in the Activity Bar, a PiCode colour family
with PiCode Dark as the default, no "trust this publisher?" prompt when
installing from Open VSX, no Copilot surfaces in the command palette, and the
agent-host settings findable in Settings.

## ADR-029
**The profile's copy of Pi's own family is pinned to the runtime, not removed.**

## ADR-030
**Durable leaves the product.** PiCode is Pi plus Gentle AI; the conversations
are Pi's own transcripts.

## ADR-031
**gentle-pi and gentle-engram enter as pinned packages**, without their
terminal extras and with telemetry off; the models of Gentle's agents are
chosen from the editor.

## ADR-032
**The Tasks block draws gentle-pi's subagents** from what gentle-pi already
publishes.

## ADR-033
**pi-intercom ships with the editor:** open chats can message each other, and
each chat is its own Pi conversation.
*Since 5.1.3 the package is gone: chats message each other through gentle-pi.*

## ADR-034
**Small updates: hotfix, minor update and release.** One numbering; a small,
signed, tested package for the previous version, with automatic rollback. See
[Updates and Hotfixes](Updates-and-Hotfixes).

## ADR-047
**Other apps on this computer can start pi chats** through a local connection that only your
Windows account on this computer can open, and each task reaches pi once. See
[Starting Chats From Other Apps](Starting-Chats-From-Other-Apps).

## ADR-048
**PiCode is released from `master`, after trying it in a local build.** `npm run build` makes
PiCode itself as a portable pack, with no channel to pick and its data in its own folder. Earlier beta and
experimental installs move to PiCode with their data. Supersedes ADR-015.

## ADR-049
**Pictures with the ChatGPT plan, through PiCode's own tool.** With a ChatGPT model selected,
the chat makes and edits pictures billed to that same plan. The reviewed third-party package
changed the speed of every request and wrote outside the profile, so PiCode ships its own tool.

## ADR-050
**Artifacts: what pi makes, in view and shareable.** The Artifacts page lists what pi created in
the project's sessions, rebuilt from the transcripts. With Pro, a file can be shared through a
public link; shared pages are served sandboxed, apart from the site, and the link can be withdrawn.

## ADR-053
**Enhance: a clearer message before sending.** A ✨ next to Send, shown only once something is
typed, rewrites the draft into a clear request using the chat, AGENTS.md, git, the files the draft
names and the project's memory. It never sends on its own and Ctrl+Z restores the draft. It uses
the chat's model in one short request, not an agent session, so each tap costs a fraction of a cent.

## ADR-054
**Your instructions, in every chat.** Pi's `APPEND_SYSTEM.md` becomes *Settings › Agent ›
Instructions*: personal rules added to the project's `AGENTS.md`, never replacing them. PiCode can
offer to save a lasting preference ("from now on…") through a *Save* / *Not now* card; nothing is
written without it. The file syncs as its own part, imports without overwriting and shows in
*Status › Context*.

---
The precedence between papers is documented in
[`docs/README.md`](https://github.com/Tomas-Platero/PiCode/blob/master/docs/README.md):
the owner's words beat everything; then the task list; then the why-papers.
