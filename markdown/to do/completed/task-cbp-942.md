# CBP-942: Update `/fast` row: fast mode on Claude Models on Google Cloud for Opus 5.5/Fable (v2.1.352)

## Summary
v2.1.352 adds fast mode on Claude Models on Google Cloud (Anthropic managed), except in Claude Desktop, for Opus 5.5 and the newest Fable; it falls back to standard speed if refused.

## Source
Claude Code v2.1.352

## Plan
Append a sentence to the `/fast` row in `src/pages/practices.html`, matching the existing Vertex AI fast-mode sentence pattern, then run both build scripts.

## Acceptance Criteria
- [x] The `/fast` row documents fast mode availability on Claude Models on Google Cloud.
