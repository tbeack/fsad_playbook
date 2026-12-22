# CBP-965: Update /fast row — fast mode for Opus 5.6 on Vertex/GCP Agent Platform (v2.1.354)

## Summary
v2.1.354 added fast mode for Opus 5.6 on Google Cloud's Agent Platform (Vertex) and Claude Models on Google Cloud (Anthropic managed) — not yet on Amazon Bedrock's Mantle endpoint. New terminal/VS Code sessions with fast mode on stay on Opus 5.5 where Opus 5.6 can't run fast.

## Source
Claude Code v2.1.354

## Plan
Append a sentence to the `/fast` row in the Cheat Sheet table in `src/pages/practices.html`.

## Acceptance Criteria
- [x] The `/fast` row documents Opus 5.6 fast-mode availability and the terminal/VS Code fallback behavior.
