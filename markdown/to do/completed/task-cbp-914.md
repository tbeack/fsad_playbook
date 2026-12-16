# CBP-914: Add auto mode blocked-command prompt note — pipes/&& allow-for-session (v2.1.348)

## Summary
v2.1.348 extends the auto mode "prompt to allow a blocked action" feature (added in v2.1.347): a blocked command that uses pipes or `&&` can now be always-allowed for the rest of the session, not just once.

## Source
Claude Code v2.1.348

## Assessment
The existing v2.1.347 bullet in `src/pages/practices.html` documents the `Ctrl+X Y` / `Ctrl+X O` prompt but predates this extension.

## Plan
Append a sentence to the existing v2.1.347 bullet noting the v2.1.348 extension for piped/`&&` commands, then run both build scripts.

## Acceptance Criteria
- [x] The bullet notes that piped/`&&` commands can be allowed for the session.
