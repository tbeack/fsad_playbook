# CBP-904: Add auto mode blocked-action prompt note — `ctrl+x y` / `ctrl+x o` (v2.1.347)

## Summary
v2.1.347 adds a prompt to allow an action that auto mode blocked, shown when Claude stops without that permission. In the terminal, `ctrl+x y` always allows it and `ctrl+x o` allows it once.

## Source
Claude Code v2.1.347

## Assessment
The "Notable settings.json Keys" callout in `src/pages/practices.html` tracks auto mode behavior changes as bullet points, but had no entry for this new recovery prompt.

## Plan
Add a new bullet to the "Notable settings.json Keys" list in `src/pages/practices.html`, right after the "Auto mode ignores approvals from skill, command and agent hooks" bullet, describing the new prompt and its keyboard shortcuts.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] A new bullet describes the blocked-action prompt.
- [x] It names both `Ctrl+X Y` and `Ctrl+X O`.
