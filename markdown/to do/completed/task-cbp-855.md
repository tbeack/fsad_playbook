# CBP-855: Document auto mode safety check ending warnings

## Summary
Claude Code v2.1.339 adds two new warnings for sessions that connect to Anthropic directly or through a gateway:
1. A warning that auto mode's built-in safety check is ending (for sessions that don't get the server-side check that replaces it).
2. A warning about what will change for hooks that edit tool input after the built-in safety check ends.

## Assessment
`src/pages/practices.html` has an auto mode / permissions section (around line 2059) and a note about auto mode safety blocks (around line 625). We need to add a note about the impending deprecation of the built-in safety check and its replacement by a server-side check, and what it means for hooks that edit tool input.

## Plan
1. Open `src/pages/practices.html`.
2. Find the auto mode paragraph (around line 2059) that ends with "...interactive sessions with no permission mode configured start in it there too."
3. Append: `As of v2.1.339, sessions that connect to Anthropic directly or through a gateway — and do not receive the server-side safety check that replaces it — see a warning that auto mode's built-in safety check is ending. Sessions using hooks that edit tool input also receive a notice about what will change. No action is required if the session receives the server-side check.`

## Acceptance Criteria
- The auto mode paragraph mentions the v2.1.339 safety check ending warning.
- The note is factual and not alarmist.
- No broken HTML.

## Status
Implemented.
