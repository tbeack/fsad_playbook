# CBP-906: Update `/logout` row — names un-revoked MCP server logins (v2.1.347)

## Summary
v2.1.347 adds a warning to `/logout` and `claude auth logout` that names the MCP server logins that could not be revoked, instead of leaving a stale server-side session unmentioned.

## Source
Claude Code v2.1.347

## Assessment
The `/logout` row in the slash command table of `src/pages/practices.html` just said "Sign out," with nothing about MCP server logins.

## Plan
Append a sentence to the `/logout` row in `src/pages/practices.html` describing the new warning.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `/logout` row mentions `claude auth logout`.
- [x] It notes that un-revoked MCP server logins are now named.
