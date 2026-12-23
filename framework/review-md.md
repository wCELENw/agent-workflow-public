# REVIEW.md: the canonical review contract

Canonical template for projects. Not a review record, and not this repository's own `REVIEW.md`.

Derived from Addy Osmani, [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) (claude.dev, 2026-11-16), reduced to what a project can adopt without the rest of that team's tooling.

Why the file exists at all: without a check the agent can run on its own work, a person can supervise one or two agents at a time; with one, dozens. An independent grader scoring against an explicit rubric gained up to ten points on the hardest tasks, which is the largest effect reported — the rubric is the part worth writing down, and this file is that rubric for review.

## What this file is

`REVIEW.md` sits at the repository root and tells one reviewer what to check for the kind of change in front of it. It is read at review time from the base or default branch, never from the change under review. The change may edit its own copy; the reviewer keeps reading the base copy, so the edit changes nothing about how that change is judged.

It is not `CLAUDE.md`:

| | `CLAUDE.md` | `REVIEW.md` |
|---|---|---|
| Reader | every agent working in the repo | the reviewer, once per change |
| Question | how do I work here? | what would I miss on this diff? |
| Content | commands, layout, conventions | triggers, checks, evidence |
| Editable by the change | yes, as normal documentation | no, the base copy is authoritative |
| Length | as short as the work allows | 10–15 items |

Every item says why it exists. A reviewer points at the rule instead of reconstructing the incident, and the author learns the rule without being told twice.

## Gates that a change cannot adjust

1. The reviewer reads `REVIEW.md`, gate scripts and test expectations from the base branch. A diff that touches them is reviewed against the base version, and the touch itself is a finding.
2. A review binds to one commit SHA. A new push makes the old verdict void; re-review the new commit, do not carry the pass forward.
3. Cheap checks run first: the repo's verify harness, then lint/build, then review, then shared CI. A red local check must not consume review time.
4. A new gate starts in `observe`: it logs what it would have blocked and blocks nothing. Move to `enforce` after the false positives are read. `off` stays available for a gate proven wrong.
5. If an optional gate blocks commits twice in a session, the next commit passes that gate only. Never bypass mandatory gates, including required independent acceptance, permission and secret protections, or explicit task prohibitions. Record the reason in the message; an agent that cannot commit will otherwise loop or invent a workaround.
6. Every commit carries how it was verified, e.g. `verify: docs-link-check` or `verify: none (docs only, no runnable step)`. `none` is legal and queryable; a missing stamp is not.
7. One reviewer, several rounds. Each round gets the findings and context of the previous one instead of re-reading everything. Do not add a second, more expensive reviewer on top of a mistuned primary.

## The checklist

Triggers are read from the diff. The reviewer checks only the items whose trigger matches, usually 3 to 10 of them. Keep the list at 15 or fewer; a 39-item list is a wish, not a gate.

| # | Trigger in the diff | Check | Why it exists |
|---|---|---|---|
| 1 | persisted record, message or session schema | old records without the new field still load; the default or backfill is named | `--resume` was assumed to read transcripts written before the new field existed |
| 2 | config, profile, permission or routing file | the change is not judging itself; a fresh process reads the new value back | a running process keeps the old config and silently serves the wrong route |
| 3 | `.env`, key, token, auth header, credential path | no literal secret in code, logs, fixtures or the report; a test proves the redaction | a leaked value in a log outlives the branch |
| 4 | network call, subprocess, queue, retry loop on a request path | bounded timeout, bounded retries, and a returned error instead of a hang | an unbounded wait looks like a slow test and hides as a flake |
| 5 | migration, backfill, data rewrite | the second run is a no-op; the rollback path is named | a migration that is only safe once is a migration that runs twice |
| 6 | money, balance, quantity, percentage arithmetic | integer minor units; the rounding rule is asserted; no float equality | float drift in totals is invisible until reconciliation |
| 7 | request payload next to a log or print | no user data or secret in the line, including error strings | a leaked line outlives the branch and no test notices |
| 8 | UI markup, style, template, client script | a real rendered check: screenshot or DOM/state assertion on the running app | a unit test can pass while the screen is broken |
| 9 | removed export, renamed route, flag or file | callers are grepped and updated in the same diff, or fail loudly | half a rename is a runtime `None`, not a compile error |
| 10 | test file changed by a fix | the edit is not the fix's own assertion being weakened; expectations are literals, not derived from the code under test | a test that moves with the bug proves nothing |
| 11 | new dependency, lockfile, tool version | already installed? pinned? offline and license impact stated | one dependency can rewrite the environment it lands in |
| 12 | a doc line stating a command, path or count | the value was produced by running it on a named host | a copied number is wrong on the next machine and nobody re-runs it |
| 13 | symlink, sync target, cross-machine path | both sides read back; the canonical path is named, not assumed | a path that exists on the author's host is not a delivered change |

Add an item only after a miss: it must occur in at least two changes, be visible from the diff, and survive three attempts to disprove it (each a concrete counterexample or a concrete failure to reproduce). Then a human approves it in a PR.

## Verify before commit

Commit only after the repo's verify harness has run on the change and the evidence exists:

- the exact command, the exit code, and the one line naming what failed;
- a screenshot or log path for anything visual or interactive;
- a stamp in the message (`verify: <harness>`, or `verify: none` with the reason).

A reviewer does not accept "it works" and does not accept a green unit suite as proof that the app starts. The harness is described in the `verify-harness` skill, and its per-repo form lives at `<repo>/.claude/skills/verify/SKILL.md`.

A flaky check is never skipped, slept on or retried until green: that trains the agent to rerun instead of fix. Find the root cause, or delete the check and record why it was deleted.

## Escalation

The reviewer runs the checks and reports failures to the author through the coordinator. The reviewer never edits the product under review. One round is one fix attempt by the author plus one rerun by the reviewer. Three rounds is the upper limit; stricter return limits take precedence. Under C5, return blockers together once, allow a second return only for a new or previously unidentified class 1–4 blocker, and never make a third return.

If a blocker remains at the applicable limit: stop, keep the failing output, and hand a person the smallest useful packet: what was tried, the exact failure, the diff surface, and the one decision needed. Do not start a fourth round, do not widen the change, and do not delete the check to make the branch green.

Repeated review of the same unresolved blocker does not reset either limit. Escalate doubts about the finding, check or requirement to a human instead of starting another round.

## Turning misses into rules

- A bug found after merge, or a reviewer miss, is replayed against three bug finders. Two finding it means it is detectable; a small diff that hides it is a candidate rule here.
- A rule about style or preference does not qualify. It must be readable from the diff and reproducible.
- Prune. Checks, harnesses and this file only grow. Remove items that never fire, merge duplicates, and drop rules whose incidents are structurally impossible now.

## Adopting this template

1. Copy to `<repo>/REVIEW.md`. Delete every row whose trigger cannot occur in that repo; 8 honest items beat 15 aspirational ones.
2. Rewrite triggers with this repo's real paths and symbols, not generic verbs.
3. Test each trigger against three recent diffs: it must match the risk and miss the noise.
4. Point `CLAUDE.md` at this file in one line; do not duplicate the checklist there.
5. Start any new gate in `observe` and read its log before enforcing.
6. Re-read the file at each release; treat it as code that can rot.

The point is not a longer review. It is that a reviewer can say what it checked, name the rule, and show evidence, so a person reviews proof instead of every diff.
