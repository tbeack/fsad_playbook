# CBP-961: Add Claude Opus 5.6 to model table + update best/opus alias row (v2.1.354)

## Summary
v2.1.354 added Claude Opus 5.6 (`claude-opus-5-6`), now the default Opus model on most plans and providers — 1M context, $4/$20 per MTok. A saved Opus 5.5 pick moves to `opus` automatically (Pro/Max at once; Team/Enterprise once an admin allows it). On Enterprise, Opus 5.6 is off at first and the default stays on Opus 5.5 until an admin turns it on.

## Source
Claude Code v2.1.354

## Plan
Insert an Opus 5.6 column into the "Current model lineup" table in `src/pages/practices.html` (before Opus 5.5, after Fable 5.2), move the "New" badge from Opus 5.5 to Opus 5.6, and update the `best`/`opus` alias row to resolve to Opus 5.6. While touching the Positioning row, also fixed a pre-existing column-count bug (it had one fewer cell than headers, misaligning Opus 4.7 through Haiku 4.5).

## Acceptance Criteria
- [x] The model table has an accurate Opus 5.6 column, and every row has exactly as many cells as headers.
- [x] The `opus`/`best` alias row resolves to Opus 5.6, noting the Enterprise admin gate and the automatic move from a saved Opus 5.5 pick.
