# CBP-831: Add `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` row (v2.1.336)

## Summary
Claude Code v2.1.336 added `CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS` so unattended retry mode can end a subagent's wait at some usage limits instead of sleeping until they reset.

## Assessment
`src/pages/practices.html`'s env var reference table already carries a `CLAUDE_CODE_RETRY_WATCHDOG_*` row family (`MAX_WAIT_MS`, `MAX_USAGE_LIMIT_WAIT_MS`, `USAGE_LIMIT_RECHECK_MS`). Same pattern — append one more row.

## Plan
1. Open `src/pages/practices.html`.
2. After the `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` row, add:
   ```
   CLAUDE_CODE_RETRY_WATCHDOG_MAX_SUBAGENT_MODEL_LIMIT_WAIT_MS — limits how long the retry
   watchdog lets a subagent wait when it hits a usage limit on its own model (v2.1.336).
   ```

## Acceptance Criteria
- The env var reference table documents the new var alongside its siblings.
- HTML is valid (no unclosed tags).

## Status
Implemented.
