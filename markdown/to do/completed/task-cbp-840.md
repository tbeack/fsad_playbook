# CBP-840: Update `/diff` row — opens beside chat, highlights file citations (rust-v0.174.0)

## Summary
Codex rust-v0.174.0 made `/diff` open alongside the chat rather than replacing the view. File citations now show the full cited line range highlighted. Supported terminals also preview local Markdown images directly in replies.

## Assessment
The `/diff` row in `src/pages/codex.html` at ~line 1004 currently reads:
> Show current changes (staged and unstaged); workspace-aware — diff is scoped to your project root

This does not reflect the new side-by-side view or citation highlights. Update the row.

## Plan
Replace the existing `/diff` row description with updated text that describes: side-by-side view beside chat, file citations with highlighted line range, and Markdown image preview in supported terminals.

## Acceptance Criteria
- The `/diff` row mentions the side-by-side view.
- The row mentions file citations with the cited line range highlighted.
- Version tag `(rust-v0.174.0)` is present alongside the existing workspace-aware note.
