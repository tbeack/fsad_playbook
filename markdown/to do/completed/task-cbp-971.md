# CBP-971: Update dangerous-`rm` paragraph — Windows auto mode checks non-literal Git Bash targets (v2.1.358)

## Summary
v2.1.358 improved auto mode on Windows: it now checks an `rm` in Git Bash whose target isn't written out literally — such as `cd out && rm -rf *` — instead of defaulting to asking the user or refusing the command outright.

## Source
Claude Code v2.1.358

## Plan
Extend the dangerous-`rm` paragraph in the Sandboxing section of `src/pages/practices.html` (the same paragraph documenting the v2.1.347 hard-refusal check and the v2.1.348 narrower Windows Git Bash check) with a new sentence for v2.1.358.

## Acceptance Criteria
- [x] The paragraph documents that, as of v2.1.358, auto mode's Windows Git Bash `rm` check also covers targets that aren't written out literally (e.g. after a `cd`, or a glob), and can now approve the command instead of only asking or refusing.
