# CBP-833: Add "automatic compaction gives up" notice bullet (v2.1.336)

## Summary
Claude Code v2.1.336 added a line that says when automatic compaction gives up, instead of leaving the state ambiguous.

## Assessment
`src/pages/practices.html`'s Context Management collapsible already carries a running bullet list of version-dated auto-compact behavior changes (toggle in `/config`, 1M-window thresholds, idle compaction). Same pattern — append one more bullet.

## Plan
1. Open `src/pages/practices.html`.
2. In the Context Management collapsible's bullet list, after the v2.1.334 auto-compact-window bullet, add:
   ```
   As of v2.1.336, Claude Code now says explicitly when automatic compaction gives up, instead
   of leaving you to infer it from a stalled or oversized context.
   ```

## Acceptance Criteria
- The Context Management collapsible documents the new notice.
- HTML is valid (no unclosed tags).

## Status
Implemented.
