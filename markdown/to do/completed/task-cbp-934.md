# CBP-934: Add auto mode note: `git status`/`diff`/`log` ask first outside auto mode; trusted-folder scope in auto mode (v2.1.349)

## Summary
v2.1.349 changes Claude's `git status`, `diff`, and `log` to ask first, except in auto mode, where they still run without asking — but only inside a folder you trust. Trust the repo's top folder, or use `--add-dir ~` if the trusted folder is your home folder.

## Source
Claude Code v2.1.349

## Assessment
The "Auto Mode Is Now the Default Starting Mode" callout paragraph in `src/pages/practices.html` already tracks `git status`-related auto mode behavior changes release by release (v2.1.329's "runs `git status` less often" note). This v2.1.349 change belongs in the same paragraph.

## Plan
Append a sentence to the auto mode callout paragraph describing the new ask-first behavior and the trusted-folder scope, then run both build scripts.

## Acceptance Criteria
- [x] The auto mode callout notes that `git status`/`diff`/`log` ask first outside auto mode, and describes the trusted-folder scope in auto mode.
