# CBP-932: Add sign-in prompt note for MCP/connector auth during a tool call (v2.1.349)

## Summary
v2.1.349 adds a sign-in prompt when an MCP server or claude.ai connector asks for authentication during a tool call, instead of the call failing silently.

## Source
Claude Code v2.1.349

## Assessment
Same `/mcp` row in `src/pages/practices.html` as CBP-931 — both are v2.1.349 MCP-related changes anchored to the same table cell.

## Plan
Append a second sentence to the `/mcp` row describing the sign-in prompt behavior, then run both build scripts.

## Acceptance Criteria
- [x] The `/mcp` row notes the new sign-in prompt for mid-call authentication.
