# CBP-872: Add auto mode note: hooks of skills, commands and agents can't approve (v2.1.345)

## Summary
v2.1.345 changes auto mode to ignore approvals from hooks of skills, commands and agents. Hooks in your settings and plugins can still approve.

## Source
Claude Code v2.1.345

## Assessment
The Notable settings.json Keys list in `src/pages/practices.html` has several auto mode notes (lines 625 to 635). None covers hook approvals.

## Plan
After the "Auto mode classifier now reviews read-only/sandboxed shell commands" item (line 633), add:

```html
<li style="margin-bottom:0.4rem;"><strong>Auto mode ignores approvals from skill, command and agent hooks (v2.1.345)</strong>: Auto mode no longer accepts an approval from a hook that a skill, command or agent defines. Hooks in your settings and plugins can still approve.</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The list has an item on auto mode ignoring hook approvals from skills, commands and agents.
- [ ] The item says hooks in settings and plugins can still approve.
- [ ] New copy has no em dashes.
