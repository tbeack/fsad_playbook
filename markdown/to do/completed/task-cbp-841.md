# CBP-841: Add reasoning summaries option to `/config` row (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 added a reasoning summary picker under Sessions in `/config`. Choose Auto, Concise, Detailed, or None for new chats. OpenAI models default to Auto in the terminal.

## Assessment
The `/config` row in `src/pages/codex.html` at ~line 1023 describes the searchable TUI preferences panel from rust-v0.163.0. It does not mention reasoning summaries. Add a brief note to the existing row.

## Plan
Append to the `/config` row (~line 1023):
"As of rust-v0.174.0, a reasoning summary picker under Sessions lets you choose Auto, Concise, Detailed, or None for new chats; OpenAI models default to Auto."

## Acceptance Criteria
- The `/config` row mentions the reasoning summary picker.
- The row mentions the four options (Auto, Concise, Detailed, None).
- Version tag `(rust-v0.174.0)` is present.
