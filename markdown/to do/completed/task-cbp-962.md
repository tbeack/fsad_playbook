# CBP-962: Add Claude Sonnet 5.6 to model table + update sonnet alias row (v2.1.354)

## Summary
v2.1.354 added Claude Sonnet 5.6 (`claude-sonnet-5-6`), now the default Sonnet model on most plans and providers — 1M context, $2/$10 per MTok. On most Bedrock regions and Claude Platform on AWS, `sonnet` and `opusplan` now resolve to Sonnet 5.6 (was 4.5 / 4.6), which turns off the to-do-list tools there since 5.6 isn't in the default opt-in model list (see CBP-970).

## Source
Claude Code v2.1.354

## Plan
Insert a Sonnet 5.6 column into the model table in `src/pages/practices.html` (before Sonnet 5.5), move the "New" badge from Sonnet 5.5 to Sonnet 5.6, and update the `sonnet` alias row to resolve to Sonnet 5.6, noting the Bedrock/AWS to-do-tools interaction.

## Acceptance Criteria
- [x] The model table has an accurate Sonnet 5.6 column.
- [x] The `sonnet` alias row resolves to Sonnet 5.6 and cross-references the to-do-tools gotcha.
