# CBP-937: Add Monitor/background note: can keep waiting or resume past the 2-hour limit in cloud/`-p`/SDK sessions (v2.1.349)

## Summary
v2.1.349 improves cloud, `-p`, and Agent SDK sessions: when a background command reaches its two-hour limit, Claude can now keep waiting for a long job, or resume it.

## Source
Claude Code v2.1.349

## Assessment
The Monitor tool paragraph in `src/pages/practices.html` already tracks background-command timeout behavior release by release (v2.1.260's one-hour-cutoff removal for subagents, v2.1.271's Monitor deadlines, v2.1.336's `BASH_DEFAULT_BACKGROUND_TIMEOUT_MS`). This change belongs in the same paragraph.

## Plan
Append a sentence to the Monitor tool paragraph describing the new two-hour-limit behavior, then run both build scripts.

## Acceptance Criteria
- [x] The Monitor tool paragraph notes that Claude can keep waiting or resume a background job past the two-hour limit in cloud/`-p`/SDK sessions.
