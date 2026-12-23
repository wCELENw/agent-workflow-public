---
name: verify-harness
description: "Use when a project needs a runnable verify harness."
---

# Build a verify harness the agent can run

A verify harness is one command that starts the real thing, drives the changed flow, and exits non-zero with evidence when the flow is broken. It is not a unit suite and not a checklist.

**Use when:** a repo has no way to prove a change works end to end, an existing `verify` step is slow or flaky, or an agent keeps reporting "done" without running anything. Review-side counterpart: [REVIEW.md](../../../framework/review-md.md), whose gates call this harness.

## What makes it a harness

1. **One command**, run from the repo root, no arguments, non-zero on failure.
2. **The real surface**: the app, service or CLI that the user or caller actually touches. Not a mock of it.
3. **Evidence on failure**: the failing step, the observed state, and a screenshot or log path. A harness that prints only "timeout" costs more than it saves.

Unit tests still exist. They are fast and precise, and they routinely pass while the feature is broken, because the test and the agent share the same misunderstanding. The harness is the check that is hard to fool.

## What to assert

| Kind | Shape | Where it pays |
|---|---|---|
| end-to-end | one real user flow from entry to visible result | default choice; hard to fool, names what broke |
| property | a statement that must never fail, thrown thousands of generated inputs at it | round-trip encode/decode, invariants (balance never negative), idempotency (running twice equals once), equivalence between a rewrite and the naive version |
| differential | old system and new system on the same inputs, differences reviewed | migrations and rewrites where behavior must not change; normalize whitespace, keep an approved-change list |

Property tests find the edges nobody thought to write; differential tests give a migration an oracle that is not the author's own spec. Use the generator library the project already has (`fast-check`, `Hypothesis`, `proptest`); do not install one for a single case.

A flaky check is never skipped, slept on or retried until green — that teaches the agent to rerun instead of fix. Root-cause it, or delete it and record why.

## Choose the surface

| Change touches | Surface to drive | Tool |
|---|---|---|
| web UI, templates, client JS | the running page | existing browser/CDP helper, Playwright if already present |
| HTTP service, API, backend | the started process and its real endpoints | shell + local port, existing test client |
| CLI, importable module | real invocation on a temp copy of the data | the project's own entrypoint |
| desktop app | the visible window | computer use |
| mobile | simulator or device | platform MCP |
| docs-only repo | structure, links, anchors | link checker + front-matter parse |

Do not add a dependency to build this. The surface usually already has a driver installed; if it does not, say so and pick the next-best surface rather than installing a framework.

## Minimum viable run

1. **Start it from a clean state.** Ephemeral port, temp data directory, seeded fixture, no leftovers from the previous run. Close what the harness started, and fail if the port was already occupied by something else.
2. **Drive 3 to 6 flows** that cover the diff, not every feature. One happy path, the changed path, one boundary the change makes reachable.
3. **Assert on state, not prose.** A visible element, a database row, an exit code, a response body. Page text is the weakest assertion: it survives broken layout and dies on a translation.
4. **Print one line per flow** (`PASS checkout`, `FAIL cart-total: expected 100, got 99.99`) and exit with the count of failures.
5. **Write evidence to a stable path**: screenshot and log under a scratch directory the harness creates, path printed on failure and on success.
6. **Keep it under two minutes.** A slow harness gets run once per branch instead of once per fix, which is the same as not having one.

## Prove it can fail

A harness that has never been red is unverified. On a throwaway copy, break the changed behavior once and confirm the harness fails on the flow that should catch it. Restore the bytes by hash and rerun green.

If the harness stays green, the assertion is not testing the change — often because the expected value is computed from the same table or constant that was broken. Rewrite the expectation as a literal.

Break-test only files you have a byte copy of. `git checkout -- <file>` / `git restore` discards the whole uncommitted candidate, not just the line you broke — copy each file to the scratch directory first, restore with `cp`, and compare `sha256sum` before and after. On a candidate that is not committed yet, the version control copy is the *pre-change* baseline, so restoring from it silently deletes the fix and the next green run proves the old code.

## Harden it

- Run it twice in a row from a clean checkout: both runs must be identical.
- No `sleep`, no retry-until-green, no "rerun if flaky". A check that needs a sleep is a race; fix the wait, do not lengthen it.
- Freeze the clock and seed randomness where the surface allows it.
- Fail on console errors and unhandled rejections collected from the real page, not on a screenshot that looks calm.
- Prove the new code is actually running: reload with cache disabled and assert a marker from the served bytes. A rebuild that did not happen looks exactly like a passing test.

## The per-repo skill is thin

The method lives here. The project keeps only the commands and identifiers at `<repo>/.claude/skills/verify/SKILL.md`, as close to the code as possible. Roughly this, and nothing more:

```markdown
---
name: verify
description: "Run before committing: start the app and drive the changed flow."
---
# verify
Start:  `./scripts/dev.sh`  (port 5173; wait for "ready" on stdout)
State:  copy `fixtures/seed.db` to `$TMPDIR/verify/` first; never touch `data/`
Flows:
  1. load /, expect the product grid with >= 3 items
  2. add the first item, expect the cart badge to read 1
  3. reload, expect the badge to still read 1
Evidence: `$TMPDIR/verify/*.png`, harness prints the failing step and path
Known: port 5173 held by another run -> kill it, do not pick 5174
```

What differs from the canon: the canon says *how to build and harden a harness*; the repo file says *how to start this app, which five flows matter, and where the evidence goes*. The repo file changes when the app changes; the canon changes when the method does.

Credit: the `verify` skill convention and the "one command, real surface, evidence" framing follow Addy Osmani, [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) (2026-11-16).

## Pitfalls

- **A stale process answers the request.** The old build is still on the port; the change was never exercised. Start on a fresh port and assert a marker from the new bytes.
- **Cached assets hide the fix.** Disable cache on reload before believing a UI result.
- **The harness's own error is filed as a product bug.** Attach error listeners to the real page, reload, and read what was collected before blaming the app.
- **A screenshot is a hypothesis.** "Too small / too light" needs a computed style or a measured contrast ratio before it becomes a finding.
- **Narrow viewport captures tile into a collage.** Set device scale factor 1 before concluding the layout broke.
- **A Promise returned by an evaluated expression comes back empty.** Await it in the driver, not in the page expression.
- **Writing to real data.** The harness seeds a temp copy; it never runs against the owner's data, live ports, or production credentials.
- **The stub compiler is not the production compiler.** Compiling the real source against a fake API still uses the dev box's SDK, so syntax the host's runtime rejects passes the gate and fails only in the live product — a host pinned to an older C# version refused `using var` with `CS1002` while the harness's newer compiler reported success on the very same bytes. Pin the harness to the host's language/engine version (or assert on the host's own compile diagnostics from its log) and treat "the harness compiles it" as no evidence about what the host accepts.
- **A quoted count is bound to one commit.** Any harness summary line, file count or timing copied into a REVIEW gate, a baseline section or the thin per-repo skill goes stale the moment the branch is rebased or merged. After changing the base, re-run the harness and update every place that quotes the number — a stale copy reads as a regression and gets "fixed" by lowering the gate.
- **Tests that skip silently still exit 0.** A fixture stored under a git-ignored path (`captures/`, `data/`) makes a fresh clone report `1 passed, 4 skipped` and prove nothing. The gate must assert a minimum executed count or fail on any skip, not just read the exit code.
- **A stand-in fixture pre-seeds the state that hides the bug.** Stand-in tests that publish `known`/`clean` state never exercise the branch where the real environment reports `unknown`, so a rule that refuses on unknown passes every test and blocks the live flow on the first run. Add one flow with the *empty* environment (nothing running, nothing observed) and assert the step is admitted.
- **A review trigger must fire from the diff.** A checklist item that names git-ignored runtime files (`data/*.json`) never matches, because those files cannot appear in a change. Point the trigger at the writer and reader code with `file:line` (the function that serialises, its call sites, and the readers) so the check actually runs.

## Loop and escalation

Run the harness, fix what it reports, run again. Three rounds is the cap: after the third failure, stop, keep the output, and hand a person the failing step, the exact command, and the decision needed. Do not delete the failing flow to get a green run; if a flow is genuinely wrong, remove it deliberately and write down why in the repo skill.
