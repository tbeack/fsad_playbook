# CBP-954: Add `earlier_results` to `claude -p --output-format json` row (v2.1.353)

## Summary
v2.1.353 adds `earlier_results` to `claude -p --output-format json`: the answers of earlier turns, when background work or another session's message starts a later turn.

## Source
Claude Code v2.1.353

## Plan
Update the `--output-format json` row in `src/pages/practices.html`'s print/programmatic mode flag table, then run both build scripts.

## Acceptance Criteria
- [x] The row documents `earlier_results` and when it appears.
