# CBP-852: Update Mods API section for v2.1.339

## Summary
Claude Code v2.1.339 adds `messages`, `tools`, and a `from` option to `$.model.complete` and `$.model.stream`. The `from` option continues a conversation from its cached prefix.

## Assessment
`src/pages/practices.html` has a Mods section (around line 3797) with a `<p>` block that covers the mods API history. The latest entry in that paragraph ends with v2.1.337 info. We need to append a v2.1.339 note.

## Plan
1. Open `src/pages/practices.html`.
2. Find the Mods API paragraph ending with "...and a `Button` can hold `Box` and `Image` elements as a picture card."
3. Append: `As of v2.1.339, <code>$.model.complete</code> and <code>$.model.stream</code> accept <code>messages</code>, <code>tools</code>, and a <code>from</code> option; pass <code>from</code> to continue a conversation from its cached prefix.`

## Acceptance Criteria
- Mods API paragraph mentions v2.1.339 changes.
- No broken HTML.

## Status
Implemented.
