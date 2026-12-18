# CBP-951: [Codex] Add Terminal Workspace note: open files and show them in the file manager from the TUI sidebar (rust-v0.179.0)

## Summary
rust-v0.179.0 lets you open files and reveal them in your desktop file manager from the TUI sidebar on macOS and Linux.

## Source
Codex CLI rust-v0.179.0 (#68082, #68294): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The Terminal Workspace collapsible (~lines 1242-1258) describes the side pane: side-chat tabs, document and image previews, subagent transcripts. It has no file actions. The release says "sidebar" and the page says "side pane", so the note links the two terms. New note.

## Plan
1. After the `leader z` note in the Terminal Workspace collapsible, add:
   `<p style="margin-top:0.75rem; font-size:0.88rem; color:var(--text-secondary);"><strong>Open files from the sidebar (rust-v0.179.0):</strong> On macOS and Linux, you can open a file from the TUI sidebar (the side pane) or show it in your desktop file manager.</p>`
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The Terminal Workspace collapsible has the new note.
- [x] The note names macOS and Linux only, and rust-v0.179.0.
- [x] New copy has no em dashes.
