# CBP-826: Add `claude mcp add --web` to the `/mcp` row (v2.1.335)

## Summary
Claude Code v2.1.335 added `claude mcp add --web` to add a remote MCP server as a claude.ai connector straight from the terminal, on paid plans.

## Assessment
`src/pages/practices.html`'s `/mcp` cheat-sheet row already carries a running list of version-dated CLI additions for this command (`claude mcp login`, `claude mcp add-json ... -`, etc). Same pattern — append one more sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/mcp` row's description:
   ```
   As of v2.1.335, claude mcp add --web adds a remote MCP server as a claude.ai connector straight from the terminal, on paid plans.
   ```

## Acceptance Criteria
- The `/mcp` cheat-sheet row documents `claude mcp add --web`.
- HTML is valid (no unclosed tags).

## Status
Implemented.
