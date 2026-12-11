# CBP-880: Add Shift-click selection to keyboard shortcuts (v2.1.345)

## Summary
v2.1.345 adds Shift-click to select text in fullscreen mode without dragging. Click the start, then Shift-click the end. It works in terminals that pass Shift-clicks to Claude Code.

## Source
Claude Code v2.1.345

## Assessment
The keyboard shortcuts table in `src/pages/practices.html` (lines 1768 to 1796) has no Shift-click row. The `Esc` row (line 1770) already mentions fullscreen text selection.

## Plan
After the `Esc` row (line 1770), add:

```html
<tr><td><kbd>Shift</kbd>+click</td><td>In fullscreen mode, select text without dragging: click the start, then Shift-click the end. Works in terminals that pass Shift-clicks to Claude Code (v2.1.345).</td></tr>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The keyboard shortcuts table has a Shift+click row.
- [ ] The row says it needs a terminal that passes Shift-clicks.
- [ ] New copy has no em dashes.
