# CBP-970: Update Todo Tools card — sonnet/opusplan on Bedrock/AWS now resolve to Sonnet 5.6 (v2.1.354)

## Summary
v2.1.354 changed `sonnet` and `opusplan` to Sonnet 5.6 in most Bedrock regions (was 4.5) and on Claude Platform on AWS (was 4.6). Since Sonnet 5.6 is not in the default to-do-tools opt-in model list, this turns the to-do list off there unless `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` is set.

## Source
Claude Code v2.1.354

## Plan
Update the "Todo Tools Are Opt-In on Newer Models" card in `src/pages/practices.html` to document this Bedrock/AWS-specific regression risk.

## Acceptance Criteria
- [x] The card documents that `sonnet`/`opusplan` on most Bedrock regions and AWS Claude Platform now resolve to Sonnet 5.6, and the opt-in env var needed to keep to-do tools working there.
