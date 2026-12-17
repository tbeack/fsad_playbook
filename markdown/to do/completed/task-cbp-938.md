# CBP-938: Update `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` row: Claude can restart a memory-pressure-stopped background command (v2.1.349)

## Summary
v2.1.349 improves background commands that are stopped because memory runs low: Claude can now restart one to keep waiting for something or to resume a job.

## Source
Claude Code v2.1.349

## Assessment
The `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` row in `src/pages/practices.html`'s hardening env var table already documents the memory-pressure reaping behavior this change improves.

## Plan
Append a sentence to the `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` row describing the new restart-to-resume behavior, then run both build scripts.

## Acceptance Criteria
- [x] The row notes that Claude can restart a memory-pressure-stopped background command to keep waiting or resume the job.
