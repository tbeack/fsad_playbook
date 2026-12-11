# CBP-847: Add mods API additions — overflowY, ui.key chords, Progress spinner, clickable Markdown paths, picture cards (v2.1.337)

## Summary
Claude Code v2.1.337 added, for mods: `overflowY="scroll"` for a mod's pane, unbound chords in `ui.key`, a spinner for a running `Progress`, clickable file paths in a mod's Markdown, and picture cards (`Button` holding `Box` and `Image` elements).

## Assessment
`src/pages/practices.html`'s mods-API paragraph (in the Mods / Hooks section) already carries a running list of version-dated mods-API additions. Same pattern — append one more sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the mods-API paragraph, after the v2.1.336 sentence:
   ```
   As of v2.1.337, a pane can set overflowY="scroll", ui.key accepts previously-unbound chords,
   a running Progress component shows a spinner, file paths in a mod's Markdown are clickable,
   and a Button can hold Box and Image elements as a picture card.
   ```

## Acceptance Criteria
- The mods-API paragraph documents the new API additions.
- HTML is valid (no unclosed tags).

## Status
Implemented.
