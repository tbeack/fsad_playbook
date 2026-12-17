# CBP-935: Update sandbox network prompt note — fails at once, card asks after the turn, `Ctrl+X O`/`Ctrl+X Y` (v2.1.349)

## Summary
v2.1.349 changes the sandbox's network prompt: a command to a site you haven't allowed now fails at once instead of waiting; a card asks about it after the turn. `Ctrl+X O` allows it for the rest of the session, `Ctrl+X Y` allows it always, and Claude retries the command.

## Source
Claude Code v2.1.349

## Assessment
The `sandbox.network.allowedDomains` row in `src/pages/practices.html`'s sandbox config table already documents how new-domain prompts behave release by release (v2.1.191's session memory, v2.1.243's no-pre-listing change). This change belongs in the same row.

## Plan
Append a sentence to the `sandbox.network.allowedDomains` row describing the new fail-fast-then-prompt-after-turn flow and the `Ctrl+X O`/`Ctrl+X Y` keys, then run both build scripts.

## Acceptance Criteria
- [x] The row describes the command failing at once, the after-turn card, and both key combinations.
