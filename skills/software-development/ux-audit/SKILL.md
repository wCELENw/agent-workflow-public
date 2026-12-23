---
name: ux-audit
description: "Use when auditing UX of a screen, flow, bot or dashboard."
---

# UX audit

Audit the experience, not the picture. Visual craft is a separate skill; this one decides whether a person can understand the state, choose the next action and recover from failure.

## When to use

- A screen, flow, bot menu or dashboard is being designed, redesigned or reviewed.
- The owner says the product "works but feels bad", "непонятно", "неудобно" or asks what happened in a flow.
- A feature changes navigation, labels, states, confirmation, empty/error behaviour or the number of steps.

Not for pure visual polish, marketing pages or a single accessibility scan. Use `interface-design` for craft, `accessibility-audit` for WCAG, `better-writing` for copy and `browser-verification` for live checks.

## Chat and bot surfaces

Telegram, Discord and Slack panels have a message state machine, not just screens. Audit callback families, stale text, menu depth, after-press state, free-text routing and confirmation separately; checklist in `references/chat-and-bot-ux.md`.

## Desktop-shell surfaces

A panel shipped in a pywebview, Electron or WebView window is audited through its own HTML, and the rules that forbid restarting the app or the thing it controls usually also cover the audit. Use the browser stand the repository already ships (scripts that render the real view model and API, write screenshots into a scratch directory, and drive several viewport widths) plus the demo scenarios built into the page; a mockup or a storybook page is not evidence. Say in the report which states came from the stand and that the native shell was not exercised — a stand proves the page, not the shell.

Audit the status model before the layout: a card whose title comes from intent («режим включён») while its status word comes from a different fact reads as «running» when nothing runs. Where a surface shows both a mode and a process, name each fact separately and check that no label merges them.

## Procedure

1. **Scope and evidence.** Name the target, entry point, audience, job, success signal and the states in scope. Inspect the real interface in the target environment; a mockup alone is not evidence. Record the build/snapshot, viewport and date.
2. **Journey.** Write the path as steps: entry → what the person sees → decision → action → result → next step. Mark dead ends, hidden actions, repeated input and places where the system does not say what happened.
3. **State matrix.** For every screen list: first run, empty, loading, partial, error, stale, repeat, cancel, permission denied. State what the person sees and what they can do. Missing states are findings, not assumptions.
4. **Comprehension.** Check one primary action per screen, labels that name the outcome, and whether the result of a press is visible. Prefer plain language over internal terms. Check the whole flow, not one screen. Before reporting a label as a terminology defect, check the domain's own source of truth (the game/domain reference, the owner) — an internal glossary can be the stale side, and a term that looks wrong to an outsider can be exactly right in the domain; label it a docs finding, not a UI finding.
5. **Usability test.** Run five representative tasks on the target viewport. For each record: task, expected result, actual result, time/hesitation, wrong turns, recovery and evidence. Do not invent participants or results; if no person is available, label the check as an expert review, not a usability test.
6. **Accessibility and behaviour.** Run the applicable accessibility skill and keyboard/focus checks. Test stale and repeat actions, back navigation and error recovery. A prototype does not prove production behaviour.
7. **Severity and fix.** Rank each finding: blocker (core task impossible), serious (major confusion or data risk), moderate (friction, still completable), minor (polish). Give the smallest concrete fix, not a redesign wish.
8. **Handoff.** Return the journey, state matrix, copy, findings with evidence, prototype and remaining work. Software implements; Visual refines craft; Architect owns changed interaction structure; Tester accepts the live result.

## Checks before delivery

- Every screen has one primary action and a visible result after it.
- Empty, loading, error, stale and repeat states are specified.
- Labels say what happens, not how the system is built.
- The flow works on the target viewport, including keyboard and focus.
- No invented data, users or test results.
- Findings separate observed behaviour, inference and opinion.
- A prototype is labelled as a prototype, never as a live fix.
- Every evidence link resolves from the report's own location: images cited from a scratch directory (gitignored, wiped by cleanup) and neighbouring documents (`../debt.md`) exist when the report is delivered.

## Report shape

```
UX review — <target>, <date>, <viewport/build>
Job: <who, what they must do>
Journey: <steps and dead ends>
Findings (by severity): <finding> — <evidence> — <smallest fix>
States: <missing or wrong states>
Tested: <tasks and result, or "expert review only">
Not covered: <scope limits>
```

Keep the report short enough to act on. One clear blocker is worth more than twenty cosmetic notes.
