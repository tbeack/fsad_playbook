# CBP-940: Update `Tool(param:value)` note: deny/ask rules can target one parameter of an MCP tool (v2.1.352)

## Summary
v2.1.352 adds support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`.

## Source
Claude Code v2.1.352

## Plan
Append a sentence to the existing `Tool(param:value)` permission rule syntax bullet in `src/pages/practices.html` extending the example to MCP tools, then run both build scripts.

## Acceptance Criteria
- [x] The `Tool(param:value)` bullet documents the MCP-tool-parameter deny/ask example.
