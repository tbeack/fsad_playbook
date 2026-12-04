# CBP-837: Add `codex --cloud` / `codex resume --cloud` / `--env` to Codex Cloud section (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 added `codex --cloud` to start a new Cloud chat from the terminal, and `codex resume --cloud` to reopen one. Pass `--env <ENV_ID>` to choose the Cloud environment for a new chat. The terminal also remembers the environment you last selected for each project. If a Cloud session disconnects, press `Ctrl+R` to reconnect manually if automatic reconnection fails.

## Assessment
The Codex Cloud section in `src/pages/codex.html` (~line 1596–1603) only shows `codex cloud`. It does not mention `--cloud`, `codex resume --cloud`, `--env <ENV_ID>`, or the reconnect shortcut. Update the code block and add a brief explanation.

The CLI Flags table (~line 1047–1068) does not have a `--cloud` row. Add one.

## Plan
1. In the CLI Flags table (after `codex queue` row, ~line 1067), add:
   `<tr><td><code>--cloud</code></td><td>Start a Cloud chat in the terminal instead of a local session. Use with <code>codex resume --cloud</code> to reopen a previous Cloud chat. Pass <code>--env &lt;ENV_ID&gt;</code> to select a Cloud environment for the new chat (rust-v0.174.0).</td></tr>`
2. In the Codex Cloud collapsible (~line 1596–1603), update the code block to include the new flags and add the reconnect note.

## Acceptance Criteria
- The CLI Flags table has a `--cloud` row.
- The Codex Cloud section shows `codex --cloud` and `codex resume --cloud` with `--env`.
- The reconnect shortcut `Ctrl+R` is mentioned.
