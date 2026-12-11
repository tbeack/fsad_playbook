# CBP-836: Add mods API `$.process.open` + `view.isScrolledBack` note (v2.1.336)

## Summary
Claude Code v2.1.336 added, for mods: `$.process.open` to hold a long-lived child process, and `view.isScrolledBack` to tell when the fullscreen transcript is scrolled away from the bottom.

## Assessment
`src/pages/practices.html`'s mods-API paragraph (in the Mods / Hooks section) already carries a running list of version-dated mods-API additions (`agent.spawn`, `$.agent.list()`, `$.ui.view`, `prompt.change`). Same pattern — append one more sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the mods-API paragraph:
   ```
   As of v2.1.336, $.process.open holds a long-lived child process for a mod, and
   view.isScrolledBack tells a mod when the fullscreen transcript has been scrolled away from
   the bottom.
   ```

## Acceptance Criteria
- The mods-API paragraph documents the new API additions.
- HTML is valid (no unclosed tags).

## Status
Implemented.
