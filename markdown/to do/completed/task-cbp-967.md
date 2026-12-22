# CBP-967: Update /mcp row — sending local files to connectors + connector-downloads folder (v2.1.354)

## Summary
v2.1.354 added sending local files to connectors that support it (terminal, VS Code, desktop app; not `-p`), asking before the first file sent to each connector, and saving files a connector offers under `connector-downloads` in `~/.claude/projects`. On Team and Enterprise, an owner turns on File transfers.

## Source
Claude Code v2.1.354

## Plan
Append a sentence to the `/mcp` row in the Cheat Sheet table in `src/pages/practices.html`.

## Acceptance Criteria
- [x] The `/mcp` row documents sending local files to connectors and the `connector-downloads` save location.
