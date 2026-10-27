# Why there are no patches (retired)

The patch machinery — the download-and-apply build, the patch
directories, their scripts and the `jq` dependency — was **removed on
2026-09-27** by the owner's decision.

PiCode's changes are **code inside the repository**: the editor source
lives in this repository with every PiCode change committed as code.
There is nothing to apply and nothing to keep composed.

Bringing a newer VS Code is a **merge against the repository** — see
[Building PiCode](Building-PiCode) and [Architecture](Architecture).
