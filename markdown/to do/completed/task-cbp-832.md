# CBP-832: Add `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` note (v2.1.336)

## Summary
Claude Code v2.1.336 added `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS` to lengthen the default time limit of background shell commands in the Agent SDK and cloud sessions, leaving foreground timeouts alone.

## Assessment
`src/pages/practices.html`'s "Monitor Tool — Background Script Streaming" collapsible already carries a running list of version-dated additions about background command behavior (the one-hour cutoff removal, Monitor watch deadlines, platform availability). Same pattern — append one more sentence.

## Plan
1. Open `src/pages/practices.html`.
2. Append to the end of the Monitor Tool collapsible's lead paragraph:
   ```
   As of v2.1.336, BASH_DEFAULT_BACKGROUND_TIMEOUT_MS lengthens the default time limit before a
   background shell command is treated as done, in the Agent SDK and cloud sessions — foreground
   command timeouts are unaffected.
   ```

## Acceptance Criteria
- The Monitor Tool collapsible documents the new env var.
- HTML is valid (no unclosed tags).

## Status
Implemented.
