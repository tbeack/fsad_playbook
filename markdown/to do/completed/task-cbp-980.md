# CBP-980: [Codex] Add Monitoring note: TUI diagnostic logs are on by default (rust-v0.180.0)

## Summary
rust-v0.180.0 writes rotating TUI diagnostic logs by default and adds recent session logs to diagnostic reports.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68619, #68620.

## Assessment
The Monitoring section covers OTEL and hooks. It says nothing about local TUI logs. New entry.

## Plan
1. New paragraph before the "Audit Logging via Hooks" callout (`src/pages/codex.html`, pre-edit line ~1600).
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The note gives the location, the size limit and the 72-hour cleanup.
- [x] The note says `RUST_LOG=off` does not stop the logs.
- [x] New copy names rust-v0.180.0 and has no em dashes.
