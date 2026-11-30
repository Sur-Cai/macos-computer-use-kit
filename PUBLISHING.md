# Publishing this toolkit

> Maintainer document, public on purpose: a fork should be able to release under
> its own npm/PyPI names without reverse-engineering this layout. Nothing here is
> secret — no credentials, no private infrastructure, no deploy internals.

Three registry artifacts can be published from this repository, plus the
Claude Code plugin that is served straight from the git repo. All are versioned
in lockstep; `tests/test_v03.py::TestVersionLockstep` fails if they drift:

| Artifact | Registry | Command |
| --- | --- | --- |
| `macos-computer-use-kit` | PyPI | `python -m build && twine upload dist/*` |
| `pi-macos-computer-use` | npm | `cd packages/pi && npm publish` |
| `dsh-macos-computer-use` | npm | `cd packages/dsh && npm publish` |
| `macos-computer-use` plugin | git (Claude Code marketplace) | push to `main`; users run `/plugin marketplace add Sur-Cai/macos-computer-use-kit` |

## Before the first publish

1. **Never commit a key.** The Jev key lives in `~/.config/typesafe/api_key` and
   the environment. Check `git status` and `git diff --cached` before pushing;
   `.gitignore` already excludes `node_modules/`, build output, and `*.png`.
2. **Bump every version together.** The manifests are independent:
   `pyproject.toml`, `src/macos_computer_use/__init__.py`,
   `packages/pi/package.json`, `packages/dsh/package.json`,
   `plugins/claude-code/.claude-plugin/plugin.json` and the plugin entry in
   `.claude-plugin/marketplace.json`. The skill copies are refreshed with
   `scripts/sync-skill.sh`.
3. **Add GitHub topics** for discoverability (Repository → About → Topics):

   ```
   mcp  mcp-server  claude-code  computer-use  macos  accessibility
   ai-agents  agent-skills  gui-automation  desktop-automation  ocr
   dsh-plugin  pi-package  opencode
   ```

   `dsh-plugin` is how <https://github.com/topics/dsh-plugin> indexes plugins;
   the `pi-package` npm keyword is what <https://pi.dev/packages> indexes.

## PyPI (the CLI)

```bash
python -m pip install --upgrade build twine
python -m build                       # sdist + wheel in dist/
twine check dist/*
TWINE_USERNAME=__token__ TWINE_PASSWORD="$PYPI_TOKEN" twine upload dist/*
```

Verify the install path in a clean venv before tagging:

```bash
python -m venv /tmp/verify && /tmp/verify/bin/pip install dist/*.whl
/tmp/verify/bin/macos-cu doctor
```

## npm: the pi package

```bash
cd packages/pi
npm run typecheck
npm pack --dry-run                    # confirm the tarball contents
npm publish                           # unscoped; use --access public inside a scope
```

The `pi` manifest (`extensions`, `skills`) plus the `pi-package` keyword are what
make the catalog pick it up. The extension is loaded through pi's TypeScript
loader, so it ships sources — no build step, and `peerDependencies` stay `"*"`.

## npm: the dsh bundle

```bash
cd packages/dsh
npm run build                         # emits lib/ ; `prepare` runs this on git installs
npm pack --dry-run
npm publish
```

The bundle contract is `dsh.bundle.patch` → `cordis.patch.yml`. Because git
installs fetch **sources**, the `prepare` script must stay self-contained (no
monorepo project references); publishing a tarball or npm package ships the
built `lib/` and needs no build permission from the user.

Users install with:

```bash
dsh plugin --profile <name> add dsh-macos-computer-use        # from npm (recommended)
dsh plugin --profile <name> add ./dsh-macos-computer-use-<version>.tgz   # from a packed tarball
```

The npm and tarball forms ship the prebuilt `lib/`, so no build permission is
needed. Installing straight from git fetches sources and runs `prepare`, which
pnpm blocks until the user allowlists it — and because the bundle lives in
`packages/dsh/` of this monorepo, the git form is only convenient for a repo
that root-mounts the package. Prefer npm or the tarball for distribution.

## Catalog listings

- **pi**: publishing to npm is enough — the gallery at <https://pi.dev/packages>
  lists packages tagged `pi-package`. This is confirmed working: the page for
  `pi-macos-computer-use` appeared shortly after the npm publish. Optionally add
  a `pi.image` or `pi.video` preview to `packages/pi/package.json` for a richer
  card.
- **dsh**: add the `dsh-plugin` GitHub topic, then open a PR against
  [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin).
  Submissions are **one YAML file per plugin** under `data/plugins/` — never edit
  the generated READMEs. For this monorepo the file is
  `data/plugins/Sur-Cai__macos-computer-use-kit--packages-dsh.yml`, with `url`
  pointing at `.../tree/main/packages/dsh` and `name` written as
  `Sur-Cai/macos-computer-use-kit#dsh` (their convention is `owner/repo#<basename>`, e.g. `#dsh-cortex` for `workspace/plugins/dsh-cortex` — not `#packages/dsh`).

  Their CI enforces a **1-day minimum repository age** (ours was created
  2026-09-22T10:22Z, so the earliest valid submission is the next day at the same
  time) and at most 3 entries per PR. Descriptions are checked against the code,
  so keep numbers and tool names exact. There is also
  [dsh-market](https://github.com/dsh-market/dsh-market) for in-app discovery.

## Release checklist

```bash
pytest -q
scripts/sync-skill.sh --check
claude plugin validate . && claude plugin validate plugins/claude-code
macos-cu mcp --list-tools         # 18 tools
macos-cu doctor                   # permissions still granted after reinstalling
(cd packages/pi  && npm ci && npm run typecheck)
(cd packages/dsh && npm ci && npm run typecheck && npm run build)
```

Tokens come from the environment for the one command that needs them
(`TWINE_PASSWORD`, `NODE_AUTH_TOKEN` via a temporary `.npmrc` outside the repo).
Never write them into the repository, and revoke any token that was pasted into
a chat or a log.

npm requires two-factor authentication to publish. Since 0.3.3 the account has
2FA on (`auth-and-writes`), so after `npm login` each `npm publish` prints an
`Authenticate your account at:` link and waits for approval in the browser. Run
the two publishes in a terminal, one at a time. Without 2FA, or with a token
that does not bypass it, npm answers `403 … Two-factor authentication … is
required to publish packages`. For PyPI, keep a project-scoped token in the
macOS keychain (`uvx keyring set https://upload.pypi.org/legacy/ __token__`) so
twine finds it without the token passing through a chat.

Then publish the artifacts and finish the release on GitHub:

```bash
twine upload dist/*                       # PyPI
(cd packages/pi  && npm publish)          # npm
(cd packages/dsh && npm publish)

git tag -a v<version> <release-commit> -m "<version>: ..."
git push origin v<version>
gh release create v<version> --title "<version>" --notes-file /tmp/notes.md --verify-tag
```

The release body is the CHANGELOG section for that version — extract it rather
than writing it twice:

```bash
python3 - <<'PY'
import re, pathlib
v = "0.3.3"  # <- version
text = pathlib.Path("CHANGELOG.md").read_text()
m = re.search(rf"^## {re.escape(v)}\n(.*?)(?=^## )", text, re.S | re.M)
pathlib.Path("/tmp/notes.md").write_text(f"## {v}\n{m.group(1)}".rstrip() + "\n")
PY
```

**Tagging is not releasing.** A version can be live on PyPI and npm while
`gh release list` still shows the previous one — the registries and the GitHub
Release are separate steps, and the release is the one that shows up on the repo
page and in watchers' feeds. Tag the *release commit*, not the follow-up docs
commit, so the tag and the published artifacts are the same source.

## Current release state

| Artifact | Published | Notes |
| --- | --- | --- |
| `macos-computer-use-kit` | PyPI `0.3.3` | `pip install macos-computer-use-kit` |
| `pi-macos-computer-use` | npm `0.3.3` | listed on pi.dev/packages |
| `dsh-macos-computer-use` | npm `0.3.3` | 11 tools; awesome-dsh-plugin PR #5753 |
| Claude Code plugin | `0.3.3` | served from this repository |

Discoverability keywords are part of the release, not an edit: npm and PyPI
metadata is immutable per version, so adding `jev` / `typesafe-ai` /
`system-one-models` required cutting 0.2.2. Keep that in mind when tweaking
keywords — batch them with something else.

npm cuts a package `description` at 255 characters, in the registry and on
npmjs.com, without warning at publish time. 0.3.2 shipped both npm packages cut
mid-word (`… semantic guards — 1`, `… safety policy, and`), and catalogs and
scrapers copied the cut text. 0.3.3 fixed both (224 and 217 characters). Keep
them under 255 characters, with the tool count near the front.

Known follow-ups: the awesome-dsh-plugin catalog PR is submitted ([#5753](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin/pull/5753)); the gate's age check self-clears when the repo crosses 1 day (2026-09-23T10:22Z) — no resubmit needed per their own message.

A follow-up carried out of 0.3.2: a ref hashes the enclosing window's title, so
a window that renames itself — browsers follow the active page's title —
invalidates every ref inside it. That was observed once against Chrome while
testing the fix (a ref printed seconds earlier failed, then the identical value
resolved again). It is documented in the `stale_ref` hint rather than fixed,
because keying the ref on a stable window identity instead of its title changes
every ref and therefore needs its own version. Batch with it: the pi extension's
tool schemas still describe a ref as "stable element ref from a snapshot (after
'#')" — correct, but no longer necessary now that both spellings resolve, and npm
metadata is immutable per version, so it rides along with that release.
