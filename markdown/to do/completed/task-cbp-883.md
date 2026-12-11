# CBP-883: Update Image attach row: several images at once, pager view (rust-v0.176.0)

## Summary
rust-v0.176.0 lets you paste several image files at once and view images in the transcript pager.

## Source
Codex CLI rust-v0.176.0

## Assessment
The Image attach row in `src/pages/codex.html` (line 985) covers single-image paste up to rust-v0.167.0.

## Plan
Append to the end of the Image attach row description (line 985), after `(rust-v0.167.0)`:

```html
. As of rust-v0.176.0, paste several image files at once, and view images in the transcript pager.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The Image attach row mentions pasting several images at once.
- [ ] The row mentions the transcript pager.
- [ ] New copy has no em dashes.
