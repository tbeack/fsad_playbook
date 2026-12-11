# CBP-870: Update async hooks note: failures show, exit code 2 message reaches Claude (v2.1.345)

## Summary
v2.1.345 fixes background hooks failing silently. You now see when one fails, and Claude gets the message of an `async` hook that exits with code 2.

## Source
Claude Code v2.1.345

## Assessment
The async hooks paragraph in `src/pages/practices.html` (line 3713) explains `"async": true`. It doesn't say what happens when an async hook fails.

## Plan
Append to the end of the async hooks paragraph (line 3713), before `</p>`:

```html
 As of v2.1.345, you see when a background hook fails, and Claude gets the message of an <code>async</code> hook that exits with code 2.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The async hooks paragraph says failures now show.
- [ ] It says Claude gets the message of an async hook that exits with code 2.
- [ ] New copy has no em dashes.
