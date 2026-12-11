# CBP-829: Add `Interrupt` hook event (v2.1.335)

## Summary
Claude Code v2.1.335 added an `Interrupt` hook event that fires when a turn is interrupted and says whether a person, another session, or the system stopped it.

## Assessment
`src/pages/practices.html`'s Hooks Reference has a "Core hooks" table (SessionStart, SessionEnd, InstructionsLoaded, UserPromptSubmit, Stop, StopFailure, MessageDisplay) and a hooks-lifecycle ASCII diagram + "Hook Events" count callout, both of which need the new event added and the count bumped from 31 to 32.

## Plan
1. Open `src/pages/practices.html`.
2. In the "Core hooks" table, add a row after `StopFailure`:
   ```html
   <tr><td><code>Interrupt</code></td><td>When a turn is interrupted — reports whether a person, another session, or the system stopped it (v2.1.335)</td></tr>
   ```
3. Update the Hooks section heading from "(31 Events)" to "(32 Events)".
4. Add `Interrupt (turn stopped early)` to the lifecycle ASCII diagram, after the `Stop / StopFailure` line.
5. Update the "31 Hook Events" callout title and body text to "32 Hook Events" / "32 hook events".

## Acceptance Criteria
- `Interrupt` appears in the Core hooks table, the lifecycle diagram, and the event count is 32 everywhere it's stated.
- HTML is valid (no unclosed tags).

## Status
Implemented.
