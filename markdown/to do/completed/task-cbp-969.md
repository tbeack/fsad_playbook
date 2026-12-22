# CBP-969: Update MEMORY.md ignoring card — 200-line/25KB load-limit startup warning (v2.1.354)

## Summary
v2.1.354 added a start-up warning and a `/status` line when auto memory's `MEMORY.md` is over its 200-line or 25KB load limit.

## Source
Claude Code v2.1.354

## Plan
Update the "✕ Ignoring MEMORY.md" anti-pattern card in `src/pages/practices.html` to mention the new load-limit warning.

## Acceptance Criteria
- [x] The card documents the 200-line/25KB load-limit warning and where it shows (start-up, `/status`).
