# CBP-853: Document `built_in` field in Hooks section

## Summary
Claude Code v2.1.339 adds `built_in` to the MCP server details that hooks receive. Claude Desktop sets it on its own servers, some of which run commands or control the computer.

## Assessment
`src/pages/practices.html` has a Hooks section that lists the fields available in hook input (around the env vars / hook input area). We need to find where hooks document the MCP server details object and add the `built_in` field. If a table or list of hook input fields exists, add `built_in` there.

## Plan
1. Open `src/pages/practices.html`.
2. Search for the hooks section that documents MCP server detail fields in hook input.
3. Add a note: `As of v2.1.339, the MCP server object in hook input includes a <code>built_in</code> boolean — Claude Desktop sets it on its own servers, some of which run commands or control the computer. Use this field to apply extra scrutiny to tool calls from built-in servers.`
4. Place this near the existing description of hook input fields for MCP-related hooks, or in a "What hooks receive" note near the hook types table.

## Acceptance Criteria
- The Hooks section documents the `built_in` field.
- Placement is logical: near the description of hook input.
- No broken HTML.

## Status
Implemented.
