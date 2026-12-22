# CBP-963: Update Default Effort by Model callout — Opus 5.6/Sonnet 5.6 default to medium, no carryover (v2.1.354)

## Summary
v2.1.354 changed effort to start at `medium` on Opus 5.6 and Sonnet 5.6; a saved effort level or `/autocompact` window from Opus 5.5 or Sonnet 5.5 does not carry over.

## Source
Claude Code v2.1.354

## Plan
Update the "Default Effort by Model" callout in `src/pages/practices.html` to name Opus 5.6/Sonnet 5.6 explicitly and add a sentence about the non-carryover of saved effort/autocompact settings.

## Acceptance Criteria
- [x] The callout names Opus 5.6 and Sonnet 5.6 and documents the carryover gotcha.
