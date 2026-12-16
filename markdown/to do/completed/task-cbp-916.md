# CBP-916: Note auto memory change — MEMORY.md no longer a strict instruction (v2.1.348)

## Summary
v2.1.348 changes auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly. Strict rules belong in `CLAUDE.md` instead.

## Source
Claude Code v2.1.348

## Assessment
This is a meaningful behavior change for guidance already in the playbook: the "✕ Ignoring MEMORY.md" anti-pattern card in `src/pages/practices.html` and the "Where Learnings Should Land" decision table both discuss what belongs in MEMORY.md vs. CLAUDE.md. The anti-pattern card is the most direct, low-risk place to add the caveat without restructuring the decision table.

## Plan
Append a note to the "✕ Ignoring MEMORY.md" anti-pattern card in `src/pages/practices.html` explaining the v2.1.348 change and reinforcing that strict rules go in CLAUDE.md, then run both build scripts.

## Acceptance Criteria
- [x] The anti-pattern card notes MEMORY.md is no longer treated as a strict instruction.
- [x] It directs strict/enforced rules to CLAUDE.md.
