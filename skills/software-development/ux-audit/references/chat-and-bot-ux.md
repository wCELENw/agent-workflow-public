# Chat and bot UX

A bot panel is a message state machine: the screen is whatever message the person is looking at, and every press changes it. A screenshot review misses most of the defects.

## What to inspect

1. **Callback families.** List every callback/data prefix and the module that owns it. Count independent grammars: one family may use `action:id`, another `verb|id`, a third a bare token. More than one grammar is a maintenance risk and a comprehension risk; name the families before proposing a unified one.
2. **After-press state.** For each button check: does the message update, does it keep old buttons, does it show a spinner or answer the callback, does it say what happened, can it be pressed twice? A press with no visible result is a blocker for the core task.
3. **Stale and expired states.** Grep every string for «устарело», «истекло», «недоступно». Different wording for the same condition is a finding; one shared stale state is the smallest fix.
4. **Menu shape.** Count top-level sections and appended module rows. A flat menu that grows with every feature hides the primary action; propose grouping and one entry point per job, not a longer list.
5. **Text and buttons.** Check whether a free-text or voice reply can be captured by an old question, a mode, or a pending confirmation. Check the fallback when the person types instead of pressing.
6. **Confirmation and reversibility.** Destructive or expensive actions need a clear confirmation and a visible result. A second press must not repeat an irreversible action.
7. **Keyboard and accessibility.** Telegram clients differ: test reply keyboard, inline keyboard, back/cancel, focus order and screen-reader labels on the target client, not only the desktop web view.
8. **Evidence.** Read the callback registry, menu builder, message formatting and state storage; then run the flow in the real client. Code alone proves the branches exist, not that the person can recover.

## Report shape

Add to the normal UX report:

```
Surface: Telegram / Discord / Slack, client and viewport
Callback families: <prefixes and owners>
Broken states: <stale, double press, no answer, lost text>
Menu depth: <top level and appended modules>
Tested: <flows actually pressed, or expert review only>
```

Do not propose a full rewrite before naming the smallest shared fix: one callback grammar, one stale label, one confirmation component. A prototype in HTML does not prove Telegram behaviour.
