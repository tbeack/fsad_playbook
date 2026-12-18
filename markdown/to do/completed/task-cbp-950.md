# CBP-950: [Codex] Update `codex agents` row: pin Cloud tasks in the Agents overview, device-local pins (rust-v0.179.0)

## Summary
rust-v0.179.0 lets you pin Cloud tasks in the agents overview. When shared sections aren't available, pins are kept on the device only.

## Source
Codex CLI rust-v0.179.0 (#68016, #68029): https://github.com/openai/codex/releases/tag/rust-v0.179.0

## Assessment
The `codex agents` row in the CLI Commands table (~line 1070) covers the Agents overview (search, archive, restore) up to rust-v0.177.0. It doesn't mention pinning Cloud tasks. Thread pins in the `/new` row (rust-v0.146.0) are for local threads in the thread picker, a separate feature. Update existing.

## Plan
1. Append to the `codex agents` row: "As of rust-v0.179.0, you can pin Cloud tasks in the Agents overview. If shared sections aren't available, Codex saves the pins on this device only."
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The `codex agents` row mentions Cloud task pins and the device-local fallback.
- [x] The row names rust-v0.179.0.
- [x] New copy has no em dashes.
