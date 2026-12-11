# CBP-849: Update `background` frontmatter row — UI "Run in background" for any running skill (v2.1.337)

## Summary
Claude Code v2.1.337 added "Run in background" for a running skill in Desktop, cloud, and Remote Control sessions (except third-party providers); `background: false` in a skill's frontmatter keeps it in the conversation (blocks that UI action).

## Assessment
`src/pages/practices.html`'s Frontmatter Reference table already has a `background` row (added v2.1.218) describing the field's existing effect on `context: fork` skills. The v2.1.337 change extends `background: false`'s effect to a new UI action available on any running skill, not just fork-context default behavior. Update the existing row rather than adding a new one — same field, extended scope.

## Plan
1. Open `src/pages/practices.html`.
2. In the Frontmatter Reference table, append to the end of the `background` row's description:
   ```
   As of v2.1.337, you can also move any already-running skill to the background from the UI in
   Desktop, cloud, and Remote Control sessions (not on third-party providers) — set
   background: false in the skill's frontmatter to keep it from being moved there.
   ```

## Acceptance Criteria
- The `background` frontmatter row documents the new UI behavior.
- HTML is valid (no unclosed tags).

## Status
Implemented.
