# CBP-976: [Codex] Update session and settings text: start, resume and open settings during a turn (rust-v0.180.0)

## Summary
rust-v0.180.0 lets you start a new session, resume a thread by name or ID, or open settings while a turn is running. The `/new` and `/clear` row no longer calls the two commands equivalent, because `/clear` still waits for the turn to end.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68939. The `/clear` limit is in `codex-rs/tui/src/slash_command.rs` (`available_during_task`) at the release tag.

## Assessment
The `/new` and `/clear` row says "both commands are equivalent". That is now wrong: `/new` works during a turn and `/clear` does not. The `/config` row and Session Management say nothing about running turns. Update existing.

## Plan
1. `/new` `/clear` row (`src/pages/codex.html`, pre-edit line ~1005).
2. `/config` row (`src/pages/codex.html`, pre-edit line ~1028).
3. New paragraph in Session Management (`src/pages/codex.html`, pre-edit line ~1301).
4. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/new` and `/clear` row states the difference during a turn.
- [x] Session Management says the `/resume` picker waits for the turn to end.
- [x] New copy names rust-v0.180.0 and has no em dashes.
