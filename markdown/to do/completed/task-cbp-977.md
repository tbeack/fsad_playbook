# CBP-977: [Codex] Add Terminal Workspace note: file links from either chat, routed by file type (rust-v0.180.0)

## Summary
rust-v0.180.0 opens file links from either chat in split view. Local documents and media open in their desktop apps. Source locations stay in the sidebar.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68566, #68986, #68987.

## Assessment
Terminal Workspace covers opening files from the sidebar (rust-v0.179.0), not links in the chat. New entry.

## Plan
1. New paragraph after the rust-v0.179.0 sidebar note (`src/pages/codex.html`, pre-edit line ~1257).
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The note covers both chats and both destinations.
- [x] The note says supported image previews stay in the sidebar.
- [x] New copy names rust-v0.180.0 and has no em dashes.
