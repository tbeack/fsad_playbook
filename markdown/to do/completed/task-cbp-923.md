# CBP-923: [Codex] Update `/statusline` row: custom MCP footer in local chats (rust-v0.178.0)

## Summary
rust-v0.178.0 lets you choose a custom MCP footer from `/statusline` in local chats, with no experimental setting and no restart.

## Source
Codex CLI rust-v0.178.0 (#66774): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The `/statusline` row (pre-edit, line ~1029) covers the credits/cost item (rust-v0.148.0) and row alignment (rust-v0.173.0). The page doesn't mention custom MCP footers. Update existing.

## Plan
1. At the end of the `/statusline` row's Action cell, add: "As of rust-v0.178.0, you can choose a custom MCP footer from <code>/statusline</code> in local chats. You don't need an experimental setting or a restart."
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/statusline` row mentions the custom MCP footer, local chats, and rust-v0.178.0.
- [x] It says no experimental setting or restart is needed.
- [x] New copy has no em dashes.
