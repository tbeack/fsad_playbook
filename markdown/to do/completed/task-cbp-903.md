# CBP-903: Update `/desktop` row — API key/Console accounts, asks before copying session (v2.1.347)

## Summary
v2.1.347 adds `claude --desktop`, and makes `/desktop` available to people signed in with an API key or a Console account, not only Claude app accounts. `/desktop` now asks for confirmation before it copies your session to Claude Desktop.

## Source
Claude Code v2.1.347

## Assessment
The `/desktop` row in the slash command table of `src/pages/practices.html` only said "Continue in Claude Code Desktop app," with no mention of the new flag, the account restriction it lifts, or the confirmation prompt.

## Plan
Append a sentence to the `/desktop` row in `src/pages/practices.html` covering `claude --desktop`, the API key/Console account support, and the confirmation prompt.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `/desktop` row mentions `claude --desktop`.
- [x] The row notes API key and Console account support.
- [x] The row notes that it asks before copying the session.
