# CBP-899: Add background MCP tool result file-save note; `anthropic/maxResultSizeChars` (v2.1.346)

## Summary
v2.1.346 changes results of background MCP tools over 50,000 characters to be saved to a file instead of staying in context, to use less context. A tool can raise this limit with `anthropic/maxResultSizeChars`.

## Source
Claude Code v2.1.346

## Assessment
The `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row in the env var table of `src/pages/practices.html` covers when a long-running MCP tool call moves to the background, but says nothing about what happens to a large result once it's backgrounded.

## Plan
Append a sentence to the `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row in `src/pages/practices.html`:

```html
As of v2.1.346, a backgrounded MCP tool's result over 50,000 characters is saved to a file instead of staying in context, to save context space. An MCP server can raise that limit for one of its tools with the <code>anthropic/maxResultSizeChars</code> annotation.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` row notes the 50,000-character file-save behavior.
- [x] The row names the `anthropic/maxResultSizeChars` annotation.
- [x] New copy has no em dashes.
