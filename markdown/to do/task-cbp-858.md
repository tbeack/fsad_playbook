# CBP-858 — [Claude] Update auto mode section — MCP browser/simulator action blocking (v2.1.340)

## Summary
Claude Code v2.1.340 changed auto mode to block browser and simulator actions from MCP servers (such as Playwright clicks) when the safety check flags them, even if an allow rule exists for the action.

## Assessment
The playbook's auto mode section (practices.html around line 2059) has a detailed paragraph describing auto mode behavior. The existing text covers the safety check ending warning (v2.1.339), the git status frequency change (v2.1.329), and other behavior changes. The new MCP browser/simulator blocking behavior is not mentioned.

## Plan
1. Read `src/pages/practices.html` lines 2055–2075 to see the full auto mode callout paragraph.
2. Append a sentence at the end of the existing paragraph at line 2059 describing the new behavior.
3. The sentence should state: as of v2.1.340, auto mode blocks browser and simulator actions from MCP servers (e.g., Playwright clicks) when the safety check flags them, even if an allow rule would otherwise permit the action.

### Text to append (before the closing `</p>`)
` As of v2.1.340, auto mode also blocks browser and simulator actions from MCP servers — such as Playwright clicks — when the safety check flags them, even if an allow rule would otherwise permit the action.`

## Acceptance Criteria
- The auto mode paragraph mentions the MCP browser/simulator blocking behavior.
- The note references that allow rules do not override a safety-check block.
- Version tag `(v2.1.340)` is included.
- No duplicate content added.
