# CBP-825: PostToolUse rewrite the tool can't use now errors instead of failing silently (v2.1.334)

## Summary
Claude Code v2.1.334 changed managed PostToolUse hooks so that when a tool can't use a rewrite, Claude gets an error that says so; return the tool's own output shape to keep the rewrite.

## Assessment
`src/pages/practices.html`'s Tool & Permission Hooks collapsible documents the `PostToolUse` output-replacement JSON shape (~line 3208–3216): `{"hookSpecificOutput": {"updatedToolOutput": "..."}}`. This change adds error feedback for the failure case (a rewrite shaped wrong for the tool) — append a sentence to the existing explanatory paragraph rather than adding a new block, consistent with how other hook-behavior nuances are folded into this paragraph.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the PostToolUse output-replacement paragraph (~line 3216):
   ```
   As of v2.1.334, for managed PostToolUse hooks, a rewrite the tool can't use now reaches Claude as an error saying so, instead of failing silently — match the tool's own output shape to keep the rewrite.
   ```

## Acceptance Criteria
- The PostToolUse output replacement note documents the v2.1.334 error-on-mismatch behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
