# CBP-955: Add `Ctrl+X d` deny-and-continue shortcut to blocked-action prompt note (v2.1.353)

## Summary
v2.1.353 adds `Ctrl+X` then `d` to deny a blocked site or command and go on to the next prompt.

## Source
Claude Code v2.1.353

## Plan
Update the "Prompt to allow a blocked action" note in `src/pages/practices.html`'s Notable settings.json Keys callout, then run both build scripts.

## Acceptance Criteria
- [x] The note documents `Ctrl+X` `D` alongside the existing `Ctrl+X Y` / `Ctrl+X O` shortcuts.
