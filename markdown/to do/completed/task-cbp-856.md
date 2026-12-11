# CBP-856 — [Claude] Update `acceptEdits` mode — `mv` ask behavior (v2.1.340)

## Summary
Claude Code v2.1.340 changed `acceptEdits` permission mode to ask before every `mv` command. Headless, background, and scheduled runs in that mode now need an explicit allow rule such as `Bash(mv *)` to let `mv` run without a prompt.

## Assessment
The playbook's Permission Modes section (practices.html around line 2031) covers `acceptEdits` mode. It lists the mode in the `Shift+Tab` cycle row (line 1768) and the `--permission-mode` CLI flag (line 1978). The auto mode callout paragraph (around line 2055–2059) is where permission mode behavior is described.

Currently there is no mention of `acceptEdits` asking before `mv`. This is a behavior change that affects anyone running headless or scheduled sessions in `acceptEdits` mode.

## Plan
1. Read `src/pages/practices.html` lines 2031–2070 to see the full Permission Modes section.
2. Find the `acceptEdits` description paragraph (or the place where the mode cycle is described).
3. After the existing `Cycle with Shift+Tab` paragraph (around line 2055), add a note about the `mv` behavior change.
4. The note should explain: as of v2.1.340, `acceptEdits` mode asks before every `mv`; headless, background, and scheduled runs in that mode need `Bash(mv *)` in their allow rules.

### HTML pattern to follow
Append a `<p style="font-size:0.85rem; color:var(--text-secondary); margin-top:0.75rem;">` paragraph after the existing "Cycle with Shift+Tab" paragraph, within the Permission Modes section.

## Acceptance Criteria
- The practices.html Permission Modes section mentions that `acceptEdits` now asks before every `mv`.
- The note references the `Bash(mv *)` allow rule pattern for headless/background/scheduled runs.
- Version tag `(v2.1.340)` is included.
- No duplicate content added.
