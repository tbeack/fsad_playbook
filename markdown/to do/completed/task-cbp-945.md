# CBP-945: Update `/diff` row: per-repository tabs, multi-repo folders (v2.1.352)

## Summary
v2.1.352 adds tabs to `/diff` for a session's repositories, such as one added with `/add-dir`, and support for sessions started in a folder holding several repositories.

## Source
Claude Code v2.1.352

## Plan
Append a sentence to the `/diff` row in `src/pages/practices.html`, then run both build scripts.

## Acceptance Criteria
- [x] The `/diff` row documents the per-repository tabs and multi-repo folder support.
