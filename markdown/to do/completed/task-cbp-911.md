# CBP-911: Update `/login` row — device-management sign-in, Enterprise Admin Console expiry warning (v2.1.347)

## Summary
v2.1.347 adds company sign-in through device management: set `inferenceIdpOidc` and `ANTHROPIC_BASE_URL` in managed settings, and people sign in through your identity provider with no `apiKeyHelper` script. It also adds a warning in the last 7 days before an Enterprise Admin Console sign-in expires, shown at startup, on stderr in `claude -p`, and as a date in `claude auth status`.

## Source
Claude Code v2.1.347

## Assessment
The `/login` row in the slash command table of `src/pages/practices.html` already tracks Enterprise Admin Console sign-in history (Workforce Identity, Entra ID, from v2.1.345/CBP-867). Both new items extend that same row.

## Plan
Append two sentences to the `/login` row in `src/pages/practices.html`: one on device-management sign-in (`inferenceIdpOidc`, `ANTHROPIC_BASE_URL`), one on the sign-in expiry warning and `claude auth status`.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The `/login` row names `inferenceIdpOidc` and `ANTHROPIC_BASE_URL`.
- [x] It notes no `apiKeyHelper` script is needed for device-management sign-in.
- [x] It notes the 7-day expiry warning and that `claude auth status` shows the date.
