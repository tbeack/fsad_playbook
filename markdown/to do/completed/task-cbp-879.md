# CBP-879: Update Plan Mode card: Claude picks Explore and Plan agents (v2.1.345)

## Summary
v2.1.345 changes plan mode. Claude now decides whether to use Explore and Plan agents, and suggests plan mode only when the right approach is unclear.

## Source
Claude Code v2.1.345

## Assessment
The Plan Mode card in the permission modes grid of `src/pages/practices.html` (line 2048) describes plan mode as read-only. It doesn't mention these changes.

## Plan
Append to the end of the Plan Mode card paragraph (line 2048), before `</p>`:

```html
 As of v2.1.345, Claude decides whether to use the Explore and Plan agents, and suggests plan mode only when the right approach is unclear.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The Plan Mode card says Claude decides whether to use Explore and Plan agents.
- [ ] It says Claude suggests plan mode only when the approach is unclear.
- [ ] New copy has no em dashes.
