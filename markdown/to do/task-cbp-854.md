# CBP-854: Update Remote Control section for v2.1.339 behavior changes

## Summary
Claude Code v2.1.339 makes two notable Remote Control behavior changes:
1. Remote Control now asks in the terminal before it turns on by default (opt-in instead of silent auto-start).
2. `disableRemoteControl: true` behavior changed: if Remote Control is now off in a settings file with that key, remove `disableRemoteControl: true` to restore it.

## Assessment
`src/pages/practices.html` has a Remote Control section (around line 2478-2510). The last bullet in that section ends with "(v2.1.251)". We need to append two new list items covering the v2.1.339 behavior changes.

## Plan
1. Open `src/pages/practices.html`.
2. Find the Remote Control section's `<ul>` and locate the last `<li>`.
3. Append two new `<li>` items:
   - One about Remote Control asking in the terminal before it turns on by default (v2.1.339), with a note that admins can still turn it on via `remoteControlAtStartup` in MDM or `managed-settings.json`.
   - One about the `disableRemoteControl` change: to restore Remote Control where it's now off, remove `disableRemoteControl: true` from settings files.

## Acceptance Criteria
- Remote Control section lists both v2.1.339 behavior changes.
- Bullet formatting matches the existing list.
- No broken HTML.

## Status
Implemented.
