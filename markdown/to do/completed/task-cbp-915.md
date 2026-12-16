# CBP-915: Add CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP env var (v2.1.348)

## Summary
v2.1.348 adds `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP`: with it set, `claude -p` restores a damaged `~/.claude.json` from its newest good backup instead of exiting.

## Source
Claude Code v2.1.348

## Assessment
The "Hardening env vars (shared environments & CI/CD)" table in `src/pages/practices.html` is the right home for this — it's exactly the kind of unattended/CI resilience var already catalogued there.

## Plan
Add a new row to the hardening env var table in `src/pages/practices.html`, near the other `claude -p` resilience rows, then run both build scripts.

## Acceptance Criteria
- [x] A new row documents `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP` and its effect.
