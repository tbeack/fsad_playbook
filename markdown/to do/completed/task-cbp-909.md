# CBP-909: Update `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row — MCP tasks in forks/subagents, more clouds; `CLAUDE_CODE_DISABLE_MCP_TASKS` (v2.1.347)

## Summary
v2.1.347 adds MCP tasks (long-running tool calls) in forks, in subagents in VS Code and Claude Desktop, and in both apps on Bedrock, Vertex and Foundry. `CLAUDE_CODE_DISABLE_MCP_TASKS=1` turns them off.

## Source
Claude Code v2.1.347

## Assessment
The `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row in the env var table of `src/pages/practices.html` already documents the backgrounding threshold and the v2.1.346 file-save behavior for large results — this is the same backgrounded-MCP-call feature ("MCP tasks") gaining broader support.

## Plan
Append a sentence to the `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row in `src/pages/practices.html` naming the new surfaces (forks, VS Code/Desktop subagents, Bedrock/Vertex/Foundry) and the `CLAUDE_CODE_DISABLE_MCP_TASKS` env var.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The row names forks and subagents in VS Code and Claude Desktop.
- [x] It names Bedrock, Vertex, and Foundry.
- [x] It names `CLAUDE_CODE_DISABLE_MCP_TASKS`.
