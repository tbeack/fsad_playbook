# CBP-850: Add `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR` env var row (v2.1.337)

## Summary
Claude Code v2.1.337 changed `claude -p` and SDK runs to end with `is_error: true` and exit 1 when auto mode could not check an action; `CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` opts out.

## Assessment
`src/pages/practices.html`'s env var table already groups the auto-mode-related env vars together (`CLAUDE_CODE_ENABLE_AUTO_MODE`, `CLAUDE_CODE_AUTO_MODE_SERVER`, `CLAUDE_CODE_AUTO_MODE_MODEL`). Add a new row in the same group, right after `CLAUDE_CODE_AUTO_MODE_MODEL`.

## Plan
1. Open `src/pages/practices.html`.
2. After the `CLAUDE_CODE_AUTO_MODE_MODEL` row, add:
   ```html
   <tr><td><code>CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1</code></td><td>As of v2.1.337,
   claude -p and SDK runs end with is_error: true and exit code 1 when auto mode couldn't check
   whether an action needed approval, instead of letting the run continue past an unchecked
   action. Set this var to opt back out of that failure behavior.</td></tr>
   ```

## Acceptance Criteria
- The env var table documents the new var and its effect.
- HTML is valid (no unclosed tags).

## Status
Implemented.
