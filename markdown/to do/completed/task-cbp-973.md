# CBP-973: [Codex] Add `--effort`, `--verbosity` and `--reasoning-summary` rows for `codex exec` and `codex review` (rust-v0.180.0)

## Summary
rust-v0.180.0 adds `--effort` to `codex exec` and `codex review`. Local runs also get `--verbosity` and `--reasoning-summary`.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68370, #68374, #68378.

## Assessment
The CLI Flags table has no row for these flags. The page covers only the matching config keys and the `/config` summary picker. New entries.

## Plan
1. Three rows after `--ephemeral` in CLI Flags (`src/pages/codex.html`, pre-edit line ~1064).
2. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] Each flag has its own row with its accepted values, or an example level for `--effort`.
- [x] `--verbosity` and `--reasoning-summary` are marked local only. `--effort` is not.
- [x] New copy names rust-v0.180.0 and has no em dashes.
