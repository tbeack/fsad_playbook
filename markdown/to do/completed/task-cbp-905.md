# CBP-905: Add hard `rm` refusal note — home folder/disk/top-level folder, even in scripts (v2.1.347)

## Summary
v2.1.347 adds a check on macOS, Linux and WSL that refuses outright to `rm` your home folder, the whole disk, or a top-level system folder, even from inside a script. It doesn't apply on self-hosted runners or with a temporary config folder.

## Source
Claude Code v2.1.347

## Assessment
`src/pages/practices.html` already has a long paragraph in the sandbox section tracking the history of the dangerous-`rm` safety prompt (v2.1.261 through v2.1.346). This is the next step in that history: a hard refusal rather than just an approval prompt.

## Plan
Append a sentence to the end of that paragraph in `src/pages/practices.html`, noting the new hard refusal and its two exceptions.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The sandbox paragraph notes the new hard refusal on macOS, Linux and WSL.
- [x] It notes the check applies even inside a script.
- [x] It notes the two exceptions (self-hosted runners, temporary config folder).
