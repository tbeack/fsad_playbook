# CBP-818: /code-review now follows root REVIEW.md from the repo's default branch (v2.1.333)

## Summary
Claude Code v2.1.333 added REVIEW.md support to `/code-review`: local reviews now follow the root `REVIEW.md` on the repository's default branch, not just a copy checked out on the current branch.

## Assessment
`src/pages/practices.html`'s `/code-review` cheat-sheet row (~line 1919) already carries a running list of version-dated behavior changes for this command (v2.1.215 through v2.1.329). This is the same pattern — append one more `As of v2.1.333, ...` sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/code-review` row's description (~line 1919), after the v2.1.329 sentence:
   ```
   As of v2.1.333, <code>/code-review</code> also follows a root <code>REVIEW.md</code> from the repository's default branch, so a local review applies it even when the current branch doesn't have its own copy checked out.
   ```

## Acceptance Criteria
- The `/code-review` cheat-sheet row documents the v2.1.333 REVIEW.md default-branch behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
