# CBP-821: `/model` picker gets a search box for lists with >25 models (v2.1.334)

## Summary
Claude Code v2.1.334 added a search box to `/model` when the list has more than 25 models, matching names and model IDs; press ↓ for `s` and number keys.

## Assessment
`src/pages/practices.html`'s `/model` cheat-sheet row (~line 1826) already carries a running list of version-dated behavior changes for this command. This is the same pattern — append one more `As of v2.1.334, ...` sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/model` row's description (~line 1826):
   ```
   As of v2.1.334, when the list has more than 25 models, the picker also gets a search box matching names and model IDs; press ↓ for s and number keys.
   ```

## Acceptance Criteria
- The `/model` cheat-sheet row documents the v2.1.334 search box behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
