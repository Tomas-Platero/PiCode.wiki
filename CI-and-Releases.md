# CI and Releases

## The two workflows

- `.github/workflows/ci.yml` — **CI**: on every push to `master` and
  `feat/**`, and on every pull request (ignoring `.md`,
  `updates/` and `wiki/`), it compiles, runs the connector tests and uploads the
  packed editor as an artifact. Consecutive pushes to a branch cancel the
  previous run.
- `.github/workflows/release.yml` — **Release**: triggered by a `v*` tag or by
  hand. It builds the portable zip and the installer, creates the GitHub
  release with their SHA-256, makes the small update package
  ([Updates and Hotfixes](Updates-and-Hotfixes)), generates the update feed,
  lands it on `master`, verifies it live and deletes the previous release.

Every release page carries a short description, a summary of what changed
grouped by type (new, fixes, performance, editor, security…) and the generated
changelog.

## Why it is fast

- **Caches**: `node_modules` + the npm cache (the pi runtime's cache too) and the
  electron binary, keyed on `package-lock.json`. With a warm tree,
  the build skips the whole `npm ci` — the step that cost 5–8 minutes cold.
- **The esbuild route**: the product compile uses Microsoft's factory route, re-enabled
  (compiling `src/` in seconds, not minutes), with `tsgo` stitched into the prepack as
  the type-check gate.
- **A single job, 4 cores**: the realistic target is ~10–15 minutes warm and under the
  40-minute timeout. Cold (first run or a moved lockfile) takes longer: that is `npm ci`,
  not a failure.

## The hard rules the release enforces

The release procedure and its rules are also documented in the repository's release
guide; the workflow carries them inside so they cannot be executed wrong:

1. The version lives **only** in `product.json`. The tag
   matches `picodeVersion` — PiCode's number, the one a release is named
   after. The release workflow **reads `version`** (the editor's number)
   from that file before tagging.
2. The new version must be **strictly greater** than the last published release
   (numeric comparison per segment).
3. The feed's commit is read from the **built** `product.json`, not from HEAD.
   A release is only published when its version is strictly newer than the
   previous one, read from the feed in the tree.
4. The feed is generated with the feed generator `--target archive --platform win32
   --arch x64` and `--installed <previous version>`; **`--force` is never passed** — if
   the generator refuses, the release stops.
5. The feed is landed on `master` **through a pull request**: the
   workflow pushes a throwaway `feed-ship-v<picodeVersion>` branch built from
   `master`, opens the PR and merges it at once (branch rules require a PR
   on every branch, and the GitHub Actions app cannot be a bypass actor here).
   Then it verifies the feed against `raw.githubusercontent.com` until seen
   live (10 tries of 20 s, with CDN cache busting), and the job summary warns
   if the repository is still **private** — the feed only reaches users while
   the repository is public.

The zip is made with 7-Zip, excluding `data/` (the portable profile is not product).
It is also uploaded as a run artifact for debugging without downloading the release.

**Only the newest release stays.** After publishing the new release, the pipeline
deletes the previous one, with its tag — always *after* publishing, so a failed run
never leaves PiCode without a release.

## How a release is published

1. Build and try it locally: `npm run build` gives you **PiCode** as a portable
   pack, with its data in its own folder, beside the installed PiCode. Release only when it looks right.
2. Bump the version in `product.json` (`version` and `picodeVersion`) (strictly greater
   than the last one).
3. Land it on `master`: commit on a branch, open a pull request and merge it. Direct
   pushes to branches are disabled for contributors; repository admins keep
   a bypass.
4. Tag `master` and push the tag: `git tag v<version> && git push origin v<version>`.
   Tags are not branches, so the tag goes straight up. The workflow does the
   rest: release + zip + SHA-256 + feed on `master`.
5. The run summary (Actions → Release → summary) carries the version, the
   commit, the SHA-256, the release and feed URLs, and the visibility warning
   if applicable.

The **manual path** (running the same steps by hand) stays valid as a fallback — for
example if Actions is unavailable; the rules are the same.

## Known build traps (still current)

- **Runner/machine RAM**: packing asks for more than 6 GB of heap. On an 8 GB machine,
  `NODE_OPTIONS="--max-old-space-size=5632"`; on 16 GB, `12288` is plenty.
- **GitHub asset downloads** during the build (`js-debug` etc.): anonymous requests run
  out (403 rate limit); with `GITHUB_TOKEN` in the environment, `fetch.ts` authenticates
  itself.
- **Installers in sequence**: the `prepare` and `build` of each format are two
  invocations — in parallel, `build` runs before `prepare` created the directory
  (`spawn /bin/sh ENOENT`).
- **npm 11 blocks install scripts** without explicit per-package approval: the prepare
  stage writes the approvals for the native packages.
- **Windows looks for Visual Studio in fixed paths**: if the tree lives elsewhere,
  `vs2022_install=<path>` is the override it honours.
- **`zip` does not exist on Windows runners**: the release zip is made with 7-Zip
  (`7z a -tzip`, preinstalled there); the local release binary follows the same rule of
  excluding `data/`.

## The pin, without an automatic watchdog

The VS Code pin (`host/upstream/stable.json`) is moved by hand (the steps are in
[Building PiCode](Building-PiCode)); the watchdog workflow that used to open the pin PR
is gone with the retired build machinery.

---
Related: [Building PiCode](Building-PiCode) · [Getting PiCode](Getting-PiCode)
