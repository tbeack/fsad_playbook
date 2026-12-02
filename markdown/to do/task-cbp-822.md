# CBP-822: `/config` adds an Auto-compact window row (v2.1.334)

## Summary
Claude Code v2.1.334 added an Auto-compact window row to `/config` to see and change the size that `/autocompact` sets.

## Assessment
`src/pages/practices.html`'s `/config` cheat-sheet row (~line 1864) already carries a running list of version-dated behavior changes for this command. This is the same pattern — append one more `As of v2.1.334, ...` sentence, and tie it back to the existing `CLAUDE_CODE_AUTO_COMPACT_WINDOW` env var row (~line 2846) which this UI row now exposes without manual env var editing.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/config` row's description (~line 1864):
   ```
   As of v2.1.334, an Auto-compact window row lets you see and change the token size at which /autocompact triggers compaction, without setting CLAUDE_CODE_AUTO_COMPACT_WINDOW by hand.
   ```

## Acceptance Criteria
- The `/config` cheat-sheet row documents the v2.1.334 Auto-compact window row.
- HTML is valid (no unclosed tags).

## Status
Implemented.
