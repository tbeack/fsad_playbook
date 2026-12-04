# CBP-843: Add MCP connection sharing by default note (rust-v0.173.0)

## Summary
Codex rust-v0.173.0 enabled MCP connection sharing by default. Codex also added support for older local servers that require `initialize` as their first request.

## Assessment
The MCP section in `src/pages/codex.html` does not mention connection sharing. The existing "Async and MCP-tool hooks" paragraph at ~line 825 covers hook behavior, not MCP connections. Find the main MCP configuration paragraph (~line 353–365 area) and add a note there.

## Plan
Add a paragraph after the "Per-tool output token limits" note (~line 365):
"**MCP connection sharing (rust-v0.173.0):** Codex shares MCP connections by default — multiple sessions reuse the same connection to each server. Older local servers that require `initialize` as their first request are also supported."

## Acceptance Criteria
- The MCP section notes that connection sharing is on by default.
- Mention of older `initialize`-first server support is present.
- Version tag `(rust-v0.173.0)` is present.
