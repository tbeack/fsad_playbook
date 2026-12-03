# CBP-828: `/login` can finish org-gateway SSO over SSH / no-display Linux (v2.1.335)

## Summary
Claude Code v2.1.335 added a way to finish signing in to your organization's gateway through its identity provider from `/login`, over SSH or on Linux with no display.

## Assessment
`src/pages/practices.html`'s `/login` cheat-sheet row already carries a running list of version-dated behavior changes for this command (keyless Console sign-in, shorter sign-in links). Same pattern — append one more sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the `/login` row's description:
   ```
   As of v2.1.335, /login can also finish signing in to your organization's gateway through its identity provider over SSH or on Linux with no display.
   ```

## Acceptance Criteria
- The `/login` cheat-sheet row documents the v2.1.335 SSH/no-display gateway sign-in path.
- HTML is valid (no unclosed tags).

## Status
Implemented.
