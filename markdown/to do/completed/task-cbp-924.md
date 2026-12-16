# CBP-924: [Codex] Update `/status` row: monthly spending and 70%/85% spend-limit warnings (rust-v0.178.0)

## Summary
In rust-v0.178.0, `/status` shows monthly spending for supported providers and gateways. Codex warns at 70% and 85% of the spending limit.

## Source
Codex CLI rust-v0.178.0 (#66752, #66772, #66783): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The `/status` row (pre-edit, line ~1036) covers usage, rate limits, permissions and estimated thread credits. It says nothing about monthly spending or spend-limit warnings. Update existing.

## Plan
1. At the end of the `/status` row's Action cell, add: "As of rust-v0.178.0, <code>/status</code> shows monthly spending for supported providers and gateways. Codex warns you at 70% and 85% of your spending limit."
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `/status` row mentions monthly spending for supported providers and gateways (rust-v0.178.0).
- [x] The row names both warning thresholds, 70% and 85%.
- [x] New copy has no em dashes.
