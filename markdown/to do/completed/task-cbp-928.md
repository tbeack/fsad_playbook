# CBP-928: [Codex] Add Windows `/agents` Cloud chats and `$` skill picker to Codex Cloud (rust-v0.178.0)

## Summary
In rust-v0.178.0, Windows users can open Cloud chats through the experimental `/agents` integration. In Cloud chats, typing `$` lets you choose uploaded skills, built-in ChatGPT skills, or skills from installed plugins.

## Source
Codex CLI rust-v0.178.0 (#66826, #66867, #66941, #67294): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The Codex Cloud & Mobile collapsible (pre-edit, lines ~1605 to ~1626) covers `codex --cloud`, `codex exec --cloud` and the rust-v0.175.0 removals. It says nothing about Windows or picking skills with `$`. The page documents no `$` skill-mention syntax anywhere else. `/agents` is not the existing `/agent` row or the `codex agents` CLI row, so the note doesn't touch those rows. New entry.

## Plan
1. After the "Removed in rust-v0.175.0" note (pre-edit, line ~1626), add:
   `<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Windows and skills in Cloud chats (rust-v0.178.0):</strong> On Windows, you can open Cloud chats through the experimental <code>/agents</code> integration. In Cloud chats, type <code>$</code> to choose uploaded skills, built-in ChatGPT skills, or skills from installed plugins.</p>`
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The Codex Cloud collapsible has the rust-v0.178.0 note.
- [x] The note calls the `/agents` integration experimental and limits it to Windows.
- [x] The note lists all three skill sources for `$`.
- [x] The `/agent` and `codex agents` rows don't change. New copy has no em dashes.
