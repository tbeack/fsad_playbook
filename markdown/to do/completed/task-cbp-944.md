# CBP-944: Add `pluginRedirects` managed setting row to Turn mods off table (v2.1.352)

## Summary
v2.1.352 adds the `pluginRedirects` managed setting so organizations can move users from a plugin to a vetted copy in a marketplace they manage, keeping its enabled state and non-secret options.

## Source
Claude Code v2.1.352

## Plan
Add a new row to the "Turn mods off" table in `src/pages/practices.html`, after the `allowManagedModsOnly` row, then run both build scripts.

## Acceptance Criteria
- [x] A new table row documents `pluginRedirects`.
