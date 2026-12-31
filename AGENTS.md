# Agent instructions — shani-ci-commons

This file applies to any AI coding assistant working in this repository
(Claude Code, opencode, Kilo Code, Cursor, Aider, or similar). Read this
before editing, and follow the verification steps before calling any change
done.

## What this repo is

Shared GitHub Actions **reusable workflows** for the Shani OS ecosystem —
`lint.yml` (shellcheck/py_compile), `test.yml` (pytest/bash test runners),
`build.yml` (docker/manifest/container builds), `security.yml` (shani-keyring
checksum sync + basic secret-pattern scanning), `notify-telegram.yml`
(chat notifications), `web-check.yml` (a real headless-Chrome run of
shani-testbed's `lib/web_client.py` against a static site - its run block was
executed verbatim against shani-docs before it shipped: 11/11), and
`validate-html.yml` (html5lib strict parse +
SRI-hash verification + staleness warning for single-page static sites;
the union of what `shani-website`/`shani-wiki` once copy-pasted). Other
repos reference these via `uses: shani8dev/shani-ci-commons/.github/workflows/<name>.yml@main`
instead of hand-rolling their own workflow logic. There is also one
**composite action**, `.github/actions/send-telegram/`, which replaces the
inline, copy-pasted Telegram curl blocks in builder/install-media workflows.
Composite actions CANNOT read the caller repo's `secrets` context (only
`inputs`, `github`, `env`, `jobs` contexts are available inside them) —
tokens must be passed in as `bot-token`/`chat-id` inputs at each call site.

## Empirical verification (mandatory)

**Reading code is analysis; running code is verification.** A change is not
verified by reading the YAML, running `python3 -c "import yaml; yaml.safe_load(...)"`,
or confirming it "looks correct." It is verified by observing the actual
behavior of the real thing in the real environment. If you haven't seen it
work (or fail) for real, it isn't verified.

## Test harness: shani-testbed (use it - and improve it, never invent around it)

The ecosystem's real test harness is the sibling repo **`../shani-testbed`**
(read its `README.md` and `AGENTS.md`). It installs a real Shani OS image with
the real installer, boots its slots (`systemd-nspawn`, and UEFI + TPM VMs),
runs real deploys and rollbacks, drives GUI apps through their accessibility
tree, and checks web pages in a real headless browser. Every command runs from
`../shani-install-media`, which provides the builder container:

```bash
cd ../shani-install-media
./run_in_container.sh build.sh test <command> ...   # `... test help` lists them all
```

**If the check you need does not exist, add it to shani-testbed - do not invent
around it.** A one-off script in this repo, a scratchpad, or a heredoc piped
into a container is lost when the session ends, and the next agent re-derives
it. Extend the harness instead (see "Extend the harness" in its AGENTS.md):

- an in-slot check -> `shani-testbed/slot-tests/<name>.sh` (`# slot-test-mode: boot`,
  prints `RESULT <name> PASS|FAIL|SKIP` lines), run by `slot-test <slot> <name>`;
- a GUI interaction or assertion -> an `app` action in `lib/app.sh`, or a walk
  through a real app as `app-scripts/<app>.actions`;
- a web check -> `lib/web_client.py`;
- a new way to boot, drive or observe -> a command or option in `lib/`;

each with a negative control (a check that cannot fail is not a check), its
self-test (`tests/run-app-actions.sh`, `tests/run-web-client.sh`, ...), and the
`usage` + README updated. One harness run at a time: disk-touching commands
take `disk/.testbed.lock` and a second run is refused. Plain nspawn boots see
the image's whole `/var`; real boots have an empty tmpfs `/var`
(`systemd.volatile=state`) - use `slot-test --volatile`, or a real UEFI boot
with `iso-install --boot-only --console-exec=CMD`, for anything touching `/var`.

### What to run for this repo

- `web-check.yml` runs shani-testbed's `lib/web_client.py` and `lib/web_serve.py`.
  A change to what a web check does belongs there, and is verified by
  `shani-testbed/tests/run-web-client.sh`. Run a workflow's `run:` block
  verbatim against a real checkout before it ships.

## Verification for any change

There is no `act`/`actionlint` installed in the default environment (check
before assuming otherwise) — verification here means extracting the embedded
shell logic from a workflow step's `run:` block and executing it for real
against a constructed test case, not just reading it:

```bash
# 1. Every workflow file must at least parse as valid YAML
python3 -c "import yaml; yaml.safe_load(open('.github/workflows/<file>.yml'))"

# 2. For embedded shell logic (the real risk surface — this class of bug
#    has already bitten this file once, see below): copy the exact shell
#    out of the `run:` block into a throwaway directory with both a
#    "should pass" and a "should fail" test case, and confirm the exit
#    code is actually right for both — not just that it runs without a
#    syntax error.
```

If you change what a workflow's `run:` step does, you MUST construct both a
positive case (nothing wrong — step should exit 0) and a negative case
(something wrong — step should exit non-zero) and run both for real. A step
that "looks like" a gate but always exits 0 is worse than no gate at all,
because it reports green.

## Audit-verified known issues

- **`security.yml`'s secret-scan step never failed the job, even on a real
  match — FIXED (2026-09-18).** `grep ... | head -20 || echo "..."` never
  fails without `pipefail`: the pipeline's exit status is `head`'s (always
  0 unless `head` itself errors), not `grep`'s, so a real secret match got
  printed but the step still reported success. Confirmed live with a
  planted, correctly-shaped fake token (`ghp_` + 36 chars): unpatched code
  printed the match and exited 0; patched code (`matches=$(grep ... ||
  true)`; explicit `exit 1` when non-empty) correctly exits 1, and a
  clean-tree negative control still exits 0. `shani-pkgbuilds` is currently
  the only real caller of `security.yml` and only passes `scan-type:
  checksum` (not `secrets`/`all`), so this specific bug was never live in
  production — but any future caller passing `secrets`/`all` would have
  gotten a no-op scan with a green checkmark.
- **`lint.yml`/`test.yml`/`build.yml`/`notify-telegram.yml`** — reviewed,
  all parse as valid YAML with correct `workflow_call` input/secret wiring;
  no equivalent always-succeeds bug found in their embedded shell logic
  (spot-checked this pass, not exhaustively execution-tested each branch).
- **`build.yml`'s `build-command` and `test.yml`'s `test-command` inputs are
  interpolated directly into a `run:`/`bash -lc "..."` step** — this is a
  script-injection surface if either input is ever sourced from something a
  non-trusted actor (e.g. a fork PR) can influence. Every current caller
  hardcodes these as literal strings in its own `.github/workflows/*.yml`
  (repo-owner-controlled), so this is safe in practice today — but never
  wire either input to PR title/body/label content or similar
  attacker-influenced text without re-reviewing this.
- **`notify-telegram.yml` puts the bot token in the request URL**
  (`https://api.telegram.org/bot${TELEGRAM_BOT_TOKEN}/...`), not just a
  header — inherent to Telegram's Bot API design, not fixable here. GitHub
  Actions masks the literal secret value in job logs since it's sourced
  from `secrets.TELEGRAM_BOT_TOKEN`, but the token is still visible in that
  runner process's argv for the duration of the `curl` call. Accepted
  tradeoff, not a bug to "fix" — just don't assume this pattern is safe to
  copy for a service with a header-based auth option instead.

## Commit discipline

Before composing a commit message, run `git log --oneline -20` (and `git
log -5 -- <touched paths>` for the files you changed) and match the
existing style — subject shape, scope prefixes, body detail level —
rather than writing in a generic format.

## Boundaries

- ✅ **Always**: construct a real positive AND negative test case for any
  changed `run:` shell logic (see "Verification for any change" above) — a
  gate that always exits 0 is worse than no gate.
- ⚠️ **Ask first**: changing a workflow's `inputs:`/`secrets:` contract —
  every caller listed below needs its call site checked or updated in the
  same change, not after.
- 🚫 **Never**: wire `build.yml`'s `build-command` or `test.yml`'s
  `test-command` inputs to PR title/body/label content or other
  attacker-influenced text (script-injection surface, currently safe only
  because every caller hardcodes these as literal strings).

## Cross-repo impact — check before calling a fix complete

Real current callers (verified via `grep -rln "shani-ci-commons"
*/.github/workflows/*.yml` across the whole `/home/shrinivaskumbhar/Documents/shani`
workspace, 2026-09-18):

- `shani-pkgbuilds` — `security.yml` (`scan-type: checksum`), `lint.yml`
- `shani-blog` — `build-manifest.yml`, `notify-telegram.yml`
- `shani-builder` — `build.yml`, `notify-telegram.yml`
- `shani-docs` — `build-manifest.yml`
- `shani-install-media` — `build.yml`, `build-image.yml` (inline Telegram
  steps → `send-telegram` composite once D2 lands)
- `shani-platform` — `ci.yml`
- `shani-insights` — `ci.yml`
- `shani-fleet` — `ci.yml`
- `shani-website` / `shani-wiki` — `validate-html.yml` (D1, once the leaf
  repos migrate)

**Not** consumers (each rolled its own standalone workflow instead):
`shani-repo`, `shani-chronoa`, `shani-backup`, `shani-keyring`,
`shani-deploy`. `shani-keyring` in particular re-implements its own
checksum-sync CI check directly rather than calling this repo's
`security.yml` — if you fix a bug in the checksum-sync logic in one place,
check whether the other needs the same fix (they are not shared code, just
the same underlying idea implemented twice, same pattern as
`shani-fleet`/`shani-insights`'s independent agent scripts).

If you change a workflow's `inputs:`/`secrets:` contract (name, type,
required-ness, default), grep every caller listed above for that workflow
file and update the call site — a caller with a stale `with:`/`secrets:`
block will fail at call time, not at edit time here.

## Where things are documented

`README.md` has the usage table and example `uses:` blocks — keep it in
sync with the actual `inputs:` schema in each workflow file when either
changes.
