# CBP-948: [Codex] Update `/tui` row: transcript select mode Vim copy motions, `Enter` opens links, expand grouped commands (rust-v0.179.0)

## Summary
rust-v0.179.0 lets you copy transcript text with Vim-style motions and open links with `Enter` in select mode. You can also expand individual commands inside grouped transcript entries.

## Source
Codex CLI rust-v0.179.0 (#67780, #67667, #68270): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The `/tui` row in the Slash Commands table (~line 1024) covers fullscreen transcript search, mouse selection, right-click copy and Shift-click. It doesn't mention select mode, Vim copy motions, link opening or grouped command entries. Update existing.

## Plan
1. Append to the `/tui` row:
   "As of rust-v0.179.0, in transcript select mode you can copy text with Vim-style motions and press <kbd>Enter</kbd> to open a link. You can expand one command inside a grouped transcript entry."
2. Don't describe how to enter select mode. The release notes don't say.
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/tui` row names Vim-style copy motions and `Enter` to open links in select mode.
- [x] The row mentions expanding one command in a grouped entry.
- [x] The row names rust-v0.179.0.
- [x] New copy has no em dashes.
