# CBP-920: [Codex] Update OpenAI row: GPT-6.3 Astra default for new chats on eligible accounts (rust-v0.178.0)

## Summary
rust-v0.178.0 makes GPT-6.3 Astra the default for new chats on eligible consumer and business accounts that have no model configured. **Try in this thread** switches without changing the saved default.

## Source
Codex CLI rust-v0.178.0 (#67276, #67370, #67380): https://github.com/openai/codex/releases/tag/rust-v0.178.0

## Assessment
The OpenAI row of the Multi-Provider Models table in `src/pages/codex.html` (pre-edit, line ~1408) already lists `gpt-6.3-astra` and says it is the bundled default (rust-v0.177.3). It says nothing about the account-based default for new chats or the **Try in this thread** option. Update existing.

## Plan
1. At the end of the OpenAI row's Configuration cell (pre-edit, line ~1408), add: "As of rust-v0.178.0, new chats default to GPT-6.3 Astra for eligible consumer and business accounts that have no model configured. Choose <strong>Try in this thread</strong> to switch without changing your saved default."
2. Leave the stale `gpt-5.5` lines (~17, ~36, ~1082) alone. They stay deferred (see the 2026-12-12 report).
3. Run `python3 scripts/build-source.py`.

## Acceptance Criteria
- [x] The OpenAI row names rust-v0.178.0, the eligible-account default for new chats, and **Try in this thread**.
- [x] The row keeps the "no model configured" qualifier.
- [x] No other rows change. New copy has no em dashes.
