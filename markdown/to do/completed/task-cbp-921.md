# CBP-921: [Codex] Add `/persistent` row: Persistent mode toggle; Tab steers the current turn (rust-v0.178.0)

## Summary
rust-v0.178.0 adds `/persistent` to toggle Persistent mode in supported chats. `Tab` steers the current turn, even while it sleeps.

## Source
Codex CLI rust-v0.178.0 (#67312, #67313): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The Slash Commands table in `src/pages/codex.html` has no `/persistent` row and the page never mentions Persistent mode. This is a new term, separate from the "Persistent reasoning" item deferred on 2026-12-12. The keyboard table already has two `Tab` rows (file picker, argument completion), so the steer behavior goes inside the new row to avoid a third, ambiguous `Tab` row. New entry.

## Plan
1. After the `/goal` row (pre-edit, line ~1000), add:
   `<tr><td><code>/persistent</code></td><td>Turn Persistent mode on or off in supported chats (rust-v0.178.0). Press <kbd>Tab</kbd> to steer the current turn, even while it sleeps.</td></tr>`
2. Don't define Persistent mode beyond what the release notes say.
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] A `/persistent` row sits right after the `/goal` row.
- [x] The row keeps the "supported chats" qualifier and names rust-v0.178.0.
- [x] The row mentions `Tab` steering, even while the turn sleeps.
- [x] New copy has no em dashes.
