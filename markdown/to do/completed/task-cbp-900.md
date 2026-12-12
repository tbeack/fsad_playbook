# CBP-900: [Codex] Add GPT-6.3 Astra as the bundled default model (rust-v0.177.3)

## Summary
rust-v0.177.3 makes GPT-6.3 Astra the default model in the bundled catalog.

## Source
Codex CLI rust-v0.177.3 (PR #67276)

## Assessment
The OpenAI row of the Multi-Provider Models table in `src/pages/codex.html` (line ~1408) lists models up to `gpt-6.2-astra`. It names GPT-6.2 Sol as the default (rust-v0.171.0). It has no entry for GPT-6.3 Astra.

## Plan
1. In the OpenAI row of the Multi-Provider Models table, add `<code>gpt-6.3-astra</code>` after `<code>gpt-6.2-astra</code>` in the model list.
2. At the end of the row's Configuration cell, add: "GPT-6.3 Astra is the new default model in the bundled catalog (rust-v0.177.3)."
3. Run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The OpenAI row lists `gpt-6.3-astra`.
- [x] The row says GPT-6.3 Astra is the new bundled default and names rust-v0.177.3.
- [x] New copy has no em dashes.
