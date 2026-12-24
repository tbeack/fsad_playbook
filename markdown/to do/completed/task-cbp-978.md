# CBP-978: [Codex] Update `/export` row: Codex asks you to retry when history is incomplete (rust-v0.180.0)

## Summary
rust-v0.180.0 fixes `/export` leaving out messages without telling you. If Codex can't load the full history, it asks you to retry and leaves your clipboard and files unchanged.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68976.

## Assessment
The `/export` row promises the complete conversation. It says nothing about a failed history load. Update existing.

## Plan
1. `/export` row (`src/pages/codex.html`, pre-edit line ~1037).
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The row describes the retry message and the unchanged clipboard and files.
- [x] New copy names rust-v0.180.0 and has no em dashes.
