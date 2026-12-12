# CBP-902: [Codex] Add GPT-6.3 Astra to Vertex AI; note Fast mode is hidden there (rust-v0.177.3)

## Summary
rust-v0.177.3 makes GPT-6.3 Astra available on Google Cloud Vertex AI and hides Fast mode there, since Vertex AI doesn't support it.

## Source
Codex CLI rust-v0.177.3 (PR #67276)

## Assessment
The Google Cloud Vertex AI row of the Multi-Provider Models table (line ~1412) lists "GPT-6.1 Sol, hosted Vertex models". It doesn't mention GPT-6.3 Astra. It doesn't say that Fast mode is missing on Vertex AI, so a user who can't find the Fast option there has nothing to explain why.

## Plan
1. In the Vertex AI row's model cell, change "GPT-6.1 Sol, hosted Vertex models" to "GPT-6.3 Astra, GPT-6.1 Sol, hosted Vertex models".
2. At the end of the row's Configuration cell, add: "As of rust-v0.177.3, GPT-6.3 Astra is available on Vertex AI. Codex hides Fast mode on Vertex AI, which doesn't support it."
3. Run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Vertex AI row lists GPT-6.3 Astra.
- [x] The row says Codex hides Fast mode on Vertex AI and names rust-v0.177.3.
- [x] New copy has no em dashes.
