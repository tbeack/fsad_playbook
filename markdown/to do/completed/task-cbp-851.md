# CBP-851: Update Code Mode section for v2.1.339

## Summary
Claude Code v2.1.339 adds Remote Control, `/background`, and `/fork` to Code Mode. It also adds "View live output" for running commands in Remote Control sessions that use Code Mode.

## Assessment
`src/pages/practices.html` has a Code Mode collapsible section (around line 2470) that currently ends with "As of v2.1.332". The paragraph at line 2470 needs a new "As of v2.1.339" sentence appended before the closing `</p>`.

## Plan
1. Open `src/pages/practices.html`.
2. Find the Code Mode paragraph ending with "...updating an existing artifact instead of creating a second one."
3. Append: `As of v2.1.339, Remote Control, <code>/background</code>, and <code>/fork</code> are available in Code Mode; running commands in a Remote Control session also offer a "View live output" action.`

## Acceptance Criteria
- Code Mode paragraph mentions v2.1.339 changes.
- No broken HTML.

## Status
Implemented.
