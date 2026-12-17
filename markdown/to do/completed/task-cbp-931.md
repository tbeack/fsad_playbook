# CBP-931: Add MCP server event subscription (beta) note to `/mcp` row (v2.1.349)

## Summary
v2.1.349 adds opt-in beta support (Pro, Max, Ultra) for subscribing to events an MCP server sends during a session, instead of only responding to tool calls.

## Source
Claude Code v2.1.349

## Assessment
The `/mcp` row in `src/pages/practices.html`'s commands table already tracks MCP capability changes release by release (skills from MCP servers, `add-json`, `add --web`, etc.). This beta feature belongs there too.

## Plan
Append a sentence to the `/mcp` row describing the event subscription beta, then run both build scripts.

## Acceptance Criteria
- [x] The `/mcp` row notes the opt-in beta event subscription feature and its plan availability.
