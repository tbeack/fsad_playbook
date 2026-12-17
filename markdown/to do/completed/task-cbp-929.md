# CBP-929: Update `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` default: 20 → 64 (32 on ≤4GB memory) (v2.1.349)

## Summary
v2.1.349 raises the default cap on concurrently-running subagents in a session from 20 to 64 (32 on a machine with 4 GB of memory or less).

## Source
Claude Code v2.1.349

## Assessment
The hardening env var table in `src/pages/practices.html` already documents `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` with the old default of 20.

## Plan
Update the `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` row in the hardening table to note the new default, then run both build scripts.

## Acceptance Criteria
- [x] The row states the new default (64, or 32 on ≤4GB memory) and the prior default.
