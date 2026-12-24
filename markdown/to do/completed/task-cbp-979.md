# CBP-979: [Codex] Add `[otel.resource_attributes]` to the config row and OTEL example (rust-v0.180.0)

## Summary
rust-v0.180.0 adds `[otel.resource_attributes]`. Use it to put the same labels, such as team or environment, on exported logs, traces and metrics.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68881.

## Assessment
The `[otel]` row and the Monitoring example cover the exporter, endpoint and protocol only. Update existing.

## Plan
1. `[otel]` config row (`src/pages/codex.html`, pre-edit line ~1104).
2. Monitoring example and a paragraph after it (`src/pages/codex.html`, pre-edit line ~1592).
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The example matches the config in the PR.
- [x] The note says the setting does not turn on an exporter.
- [x] New copy names rust-v0.180.0 and has no em dashes.
