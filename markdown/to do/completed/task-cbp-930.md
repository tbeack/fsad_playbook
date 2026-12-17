# CBP-930: Add `CLAUDE_CODE_WEB_SEARCH_MODEL` env var (v2.1.349)

## Summary
v2.1.349 adds `CLAUDE_CODE_WEB_SEARCH_MODEL` to choose the model that runs web searches and summarizes the results.

## Source
Claude Code v2.1.349

## Assessment
The hardening env var table in `src/pages/practices.html` already documents the WebSearch budget env vars (`CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION`, `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`). This new var belongs right next to them.

## Plan
Add a new row for `CLAUDE_CODE_WEB_SEARCH_MODEL` directly after `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR`, then run both build scripts.

## Acceptance Criteria
- [x] A new row documents `CLAUDE_CODE_WEB_SEARCH_MODEL`.
