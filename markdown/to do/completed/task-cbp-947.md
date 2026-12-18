# CBP-947: [Codex] Add `Ctrl+X` `o` Conversation only shortcut row (rust-v0.179.0)

## Summary
rust-v0.179.0 adds a Conversation only shortcut. Press `Ctrl+X` then `o` to hide both sidebars and focus on the conversation. The draft stays.

## Source
Codex CLI rust-v0.179.0 (#68006): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The Keyboard Shortcuts table in `src/pages/codex.html` (~lines 970-988) has no row for this shortcut. The page never mentions sidebars by that name. The Terminal Workspace collapsible describes the side pane. New entry.

## Plan
1. After the `Tab` argument-completion row (pre-edit, line ~987), add:
   `<tr><td><kbd>Ctrl+X</kbd> <kbd>o</kbd></td><td>Conversation only: hide both sidebars and focus on the conversation. Your draft stays (rust-v0.179.0).</td></tr>`
2. Use the release wording "`Ctrl+X` then `o`". Don't call it "leader o", because the release doesn't say it follows a remapped leader key.
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] A `Ctrl+X` `o` row sits after the `Tab` argument-completion row.
- [x] The row says both sidebars hide and the draft stays.
- [x] The row names rust-v0.179.0.
- [x] New copy has no em dashes.
