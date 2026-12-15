# CBP-908: Add skills-from-MCP-servers (beta) note to `/mcp` row; `disableDirectMcpSkills` (v2.1.347)

## Summary
v2.1.347 adds skills from MCP servers (beta) on Bedrock, Vertex, Foundry and other clouds, though not in `claude -p`, if an admin sets `disableDirectMcpSkills` to `false` in managed settings.

## Source
Claude Code v2.1.347

## Assessment
The `/mcp` row in the slash command table of `src/pages/practices.html` already tracks a long history of MCP-related CLI changes as trailing sentences. This beta feature fits the same row.

## Plan
Append a sentence to the `/mcp` row in `src/pages/practices.html` describing the beta, its supported platforms, the `claude -p` exclusion, and the `disableDirectMcpSkills` managed setting.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `/mcp` row notes skills can load from an MCP server (beta).
- [x] It names the supported clouds and the `claude -p` exclusion.
- [x] It names `disableDirectMcpSkills`.
