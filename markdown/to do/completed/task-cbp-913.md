# CBP-913: Add Windows-specific rm home-folder refusal scope note (v2.1.348)

## Summary
v2.1.348 adds a Windows-specific check that refuses an `rm` of your home folder when typed directly into a Git Bash command — but not one inside a script, `bash -c`, or PowerShell. This is narrower than the v2.1.347 hard refusal already documented for macOS, Linux, and WSL (which applies even inside scripts).

## Source
Claude Code v2.1.348

## Assessment
The sandbox/`rm` safety paragraph in `src/pages/practices.html` already tracks the macOS/Linux/WSL hard refusal from v2.1.347 in detail. The new Windows check has a meaningfully different (narrower) scope, so it's worth calling out explicitly to avoid readers assuming Windows has the same coverage.

## Plan
Append a sentence to the end of the existing rm-refusal paragraph in `src/pages/practices.html` describing the Windows-specific, Git-Bash-only scope, then run both build scripts.

## Acceptance Criteria
- [x] The paragraph notes the Windows Git Bash direct-command refusal.
- [x] It notes the refusal does not cover scripts, `bash -c`, or PowerShell on Windows.
