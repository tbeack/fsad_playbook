# CBP-968: Add sandbox.filesystem.ask setting row (v2.1.354)

## Summary
v2.1.354 added `sandbox.filesystem.ask`: paths that sandboxed commands can't open until you allow them on a prompt — a middle ground between always-allowed (`allowRead`/`allowWrite`) and never-allowed (`denyRead`).

## Source
Claude Code v2.1.354

## Plan
Add a new row to the sandbox filesystem settings table in `src/pages/practices.html`, right after `sandbox.filesystem.disabled`.

## Acceptance Criteria
- [x] A new table row documents `sandbox.filesystem.ask`.
