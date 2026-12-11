# CBP-820: Notice when a held cross-session message expires unanswered (v2.1.333)

## Summary
Claude Code v2.1.333 added a notice for when a held cross-session message (from `crossSessionInbound`/`dialogExpiry`) expires without being answered, instead of the message silently disappearing.

## Assessment
`src/pages/practices.html`'s Agent Teams section has a long, version-dated cross-session `SendMessage`/`ListAgents` paragraph (~line 2235) already covering the held-message approval dialog through v2.1.332 ("Always deliver", added by CBP-817). This is the same dialog, so the new notice belongs at the end of that paragraph.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the cross-session `SendMessage` paragraph (~line 2235), after the v2.1.332 sentence:
   ```
   As of v2.1.333, Claude also shows a notice when a held message like this expires unanswered, instead of it silently disappearing.
   ```

## Acceptance Criteria
- The cross-session messaging paragraph documents the v2.1.333 expired-message notice.
- HTML is valid (no unclosed tags).

## Status
Implemented.
