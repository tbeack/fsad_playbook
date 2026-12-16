# CBP-919: Add fullscreen keyboard shortcuts — select-from-cursor and open-link (v2.1.348)

## Summary
v2.1.348 adds two fullscreen-mode keyboard shortcuts: `Shift+Left` at an empty prompt shows a cursor in the transcript to select text from without a mouse, and `Ctrl+]` opens the link under the text cursor.

## Source
Claude Code v2.1.348

## Assessment
The Keyboard Shortcuts table in `src/pages/practices.html`'s cheat sheet section already documents related fullscreen text-selection shortcuts (`Shift`+click, v2.1.345). These two new shortcuts belong right next to it.

## Plan
Add two new rows to the Keyboard Shortcuts table in `src/pages/practices.html`, directly after the `Shift`+click row, then run both build scripts.

## Acceptance Criteria
- [x] A new row documents `Shift+Left`.
- [x] A new row documents `Ctrl+]`.
