# CBP-830: Add `/access` command row — verification programs (v2.1.335)

## Summary
Claude Code v2.1.335 added `/access` to view the verification programs your claude.ai account is in, such as the Cyber Verification Program.

## Assessment
No prior CBP has documented `/access`. `src/pages/practices.html`'s cheat-sheet command table has no existing row for it. Add a new row near `/add-dir` (account/access-related commands cluster alphabetically close).

## Plan
1. Open `src/pages/practices.html`.
2. Add a new row immediately before the `/add-dir` row:
   ```html
   <tr><td><code>/access</code></td><td>View the verification programs your claude.ai account is enrolled in, such as the Cyber Verification Program (v2.1.335).</td></tr>
   ```

## Acceptance Criteria
- A new `/access` row exists in the cheat-sheet command table.
- HTML is valid (no unclosed tags).

## Status
Implemented.
