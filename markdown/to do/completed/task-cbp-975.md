# CBP-975: [Codex] Add MCP note: Codex follows long-running MCP tasks and shows live progress (rust-v0.180.0)

## Summary
rust-v0.180.0 follows long-running MCP tasks until they finish and shows live progress in the TUI and in `codex exec`. The connection must use MCP 2026-07-28. Codex checks eligible local stdio servers for it by default. HTTP servers need the `mcp_2026_07_28` feature, which is off by default.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68372, #68972.

## Assessment
The MCP section has no text on tasks or progress. New entry.

## Plan
1. New paragraph after "MCP connection sharing by default" (`src/pages/codex.html`, just before the MCP step cards).
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The note says the server must support MCP tasks and the connection must use MCP 2026-07-28.
- [x] The note names the TUI, `codex exec` and the JSON field.
- [x] New copy names rust-v0.180.0 and has no em dashes.
