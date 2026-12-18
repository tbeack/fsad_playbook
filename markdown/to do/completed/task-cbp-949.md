# CBP-949: [Codex] Update `/mcp login` row: MCP server name autocomplete (rust-v0.179.0)

## Summary
rust-v0.179.0 autocompletes MCP server names when you use `/mcp login`.

## Source
Codex CLI rust-v0.179.0 (#67641): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The `/mcp login <name>` row (~line 1019) says only that you can sign in from the TUI (rust-v0.161.0). The `Tab` row (~line 987) covers completion of the command name itself (`/mcp lo` to `/mcp login`, rust-v0.172.0), not server names. Update existing.

## Plan
1. Append to the `/mcp login <name>` row: "As of rust-v0.179.0, <code>/mcp login</code> autocompletes MCP server names."
2. Leave the `Tab` row unchanged.
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/mcp login` row mentions server name autocomplete with rust-v0.179.0.
- [x] The `Tab` row is unchanged.
- [x] New copy has no em dashes.
