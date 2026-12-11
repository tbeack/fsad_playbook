# CBP-864 — Add `tui.max_conversation_width` to Codex config reference (rust-v0.175.0)

## Summary
Codex CLI rust-v0.175.0 adds `tui.max_conversation_width`: a `config.toml` key that limits the width of conversations and the prompt box on wide terminals. Useful for readability on ultrawide displays.

## Assessment
The config.toml table in `src/pages/codex.html` around lines 1097-1098 already lists `tui.auto_recap` and `tui.notification_method`. The `tui.max_conversation_width` key is not present and should be added after `tui.notification_method`.

## Plan
In `src/pages/codex.html`, find the row for `tui.notification_method` (line 1098) and insert a new row after it:

```html
<tr><td><code>tui.max_conversation_width</code></td><td>Limit the width of the conversation and prompt box on wide terminals. Set to a column count (e.g. <code>120</code>) to keep lines readable on ultrawide displays (rust-v0.175.0)</td><td>—</td></tr>
```

## Acceptance Criteria
- The `tui.max_conversation_width` row appears in the Codex config table, after `tui.notification_method`.
- The description explains the ultrawide terminal use case.
