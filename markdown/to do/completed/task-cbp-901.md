# CBP-901: [Codex] Add GPT-6.3 Astra to Amazon Bedrock (rust-v0.177.3)

## Summary
rust-v0.177.3 makes GPT-6.3 Astra available on Amazon Bedrock, with global and US cross-region profiles for Bedrock Runtime.

## Source
Codex CLI rust-v0.177.3 (PR #67276)

## Assessment
The Amazon Bedrock row of the Multi-Provider Models table (line ~1410) lists models up to `gpt-6.1-sol`. The Amazon Bedrock collapsible (line ~1497) tracks each model added to Bedrock but stops at rust-v0.164.0. Neither mentions GPT-6.3 Astra.

## Plan
1. In the Amazon Bedrock row, add `<code>gpt-6.3-astra</code>` after `<code>gpt-6.1-sol</code>` in the model list.
2. At the end of the row's Configuration cell, add: "; GPT-6.3 Astra is available on Bedrock, with global and US cross-region profiles for Bedrock Runtime (rust-v0.177.3)".
3. At the end of the Amazon Bedrock collapsible paragraph, add: "As of rust-v0.177.3, <strong>GPT-6.3 Astra</strong> is available on Amazon Bedrock. Bedrock Runtime gets global and US cross-region profiles for it."
4. Run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Bedrock row lists `gpt-6.3-astra` and names rust-v0.177.3.
- [x] The Bedrock collapsible mentions GPT-6.3 Astra and the Runtime cross-region profiles.
- [x] Neither place calls GPT-6.3 Astra the Bedrock default (the release note only says "available").
- [x] New copy has no em dashes.
