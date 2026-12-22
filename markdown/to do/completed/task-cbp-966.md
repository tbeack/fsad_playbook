# CBP-966: Add Shift+Up/Down effort keyboard shortcut row (v2.1.354)

## Summary
v2.1.354 added `Shift+Up`/`Shift+Down` (Apple Terminal: `Ctrl+X` then `=` or `-`) to raise or lower effort by one step, on cloud sessions and the newest models only; not available on the Claude apps gateway or the Claude API with telemetry disabled.

## Source
Claude Code v2.1.354

## Plan
Add a new row to the Keyboard Shortcuts table in `src/pages/practices.html`, grouped near the other effort/model/fast-mode shortcuts (`Option+T`, `Option+P`, `Option+O`).

## Acceptance Criteria
- [x] A new keyboard shortcut row documents `Shift+Up`/`Shift+Down`, its Apple Terminal alternative, and its availability scope.
