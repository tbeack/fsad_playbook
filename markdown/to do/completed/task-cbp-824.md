# CBP-824: `/code-review` local reviews follow folder-level REVIEW.md (v2.1.334)

## Summary
Claude Code v2.1.334 added folder-level REVIEW.md support to `/code-review`: local reviews also follow REVIEW.md files in folders above a committed change, not just the repo root.

## Assessment
`src/pages/practices.html`'s `/code-review` cheat-sheet row (~line 1919) already documents the v2.1.333 root-REVIEW.md-from-default-branch behavior as the most recent entry in its running version-dated list. This is a direct continuation of that same feature — append one more `As of v2.1.334, ...` sentence. The separate "Create a REVIEW.md" setup-guide step card (~line 1017) describes the cloud GitHub Code Review product's own root-REVIEW.md behavior and is out of scope here, since the changelog entry is specifically about local (`/code-review`) reviews.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/code-review` row's description (~line 1919), after the v2.1.333 sentence:
   ```
   As of v2.1.334, local reviews also follow REVIEW.md files in folders above a committed change, not just the repo root.
   ```

## Acceptance Criteria
- The `/code-review` cheat-sheet row documents the v2.1.334 folder-level REVIEW.md behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
