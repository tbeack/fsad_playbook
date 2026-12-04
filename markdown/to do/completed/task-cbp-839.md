# CBP-839: Add `onFailure = "block"` for synchronous command/MCP tool hooks (rust-v0.173.0)

## Summary
Codex rust-v0.173.0 added an `onFailure` field for synchronous command and MCP tool hooks. Set `onFailure = "block"` to make a failed `PreToolUse` check prevent the tool from running. Previously, only exit code 2 could block a tool call.

## Assessment
The hooks configuration paragraph in `src/pages/codex.html` (~line 825) describes async hooks and timeout behavior from rust-v0.148.0 but does not mention `onFailure`. Add a sentence to that paragraph.

The hooks config.toml example code block (~line 834–854) could also show `onFailure = "block"` on the PreToolUse hook entry.

## Plan
1. Append a sentence to the hooks configuration paragraph at ~line 825:
   "As of rust-v0.173.0, synchronous command and MCP tool hooks support `onFailure = "block"` — a failed `PreToolUse` hook with this field set prevents the tool from running without requiring exit code 2."
2. Add `onFailure = "block"` to the PreToolUse hook example in the code block.

## Acceptance Criteria
- The hooks configuration paragraph mentions `onFailure = "block"`.
- Version tag `(rust-v0.173.0)` is present.
- The code block example shows `onFailure = "block"` on the PreToolUse hook.
