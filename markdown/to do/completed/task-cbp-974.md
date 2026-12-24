# CBP-974: [Codex] Add `codex exec` rows for service tier, approval reviewer, web search and memory reads (rust-v0.180.0)

## Summary
rust-v0.180.0 adds flags to local `codex exec` runs: `--service-tier`, `--approvals-reviewer`, `--web-search`, and `--read-memories` or `--no-read-memories`. The `web_search` config row now also lists the `indexed` mode.

## Source
Codex CLI rust-v0.180.0: https://github.com/openai/codex/releases/tag/rust-v0.180.0
#68914, #68935, #68944, #68947. The `indexed` meaning comes from https://learn.chatgpt.com/docs/config-file/config-reference.

## Assessment
The CLI Flags table has no row for these flags. The `web_search` config row leaves out `indexed`. Each flag works with a different set of subcommands, so each row states its own limits. The CLI value is `auto-review`; the config value is `auto_review`.

## Plan
1. Four rows after `codex exec fork` in CLI Flags (`src/pages/codex.html`, pre-edit line ~1069).
2. `web_search` config row (`src/pages/codex.html`, pre-edit line ~1092).
3. Example in the CI/CD Integration code block (`src/pages/codex.html`, pre-edit line ~1369).
4. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] Each row says it is for local runs and names the subcommands it works with.
- [x] The CLI value `auto-review` and the config value `auto_review` are not mixed up.
- [x] The `web_search` row lists four modes.
- [x] New copy names rust-v0.180.0 and has no em dashes.
