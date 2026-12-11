# CBP-886: Update `/plugins` row: Cloud search and autocomplete (rust-v0.177.0)

## Summary
rust-v0.177.0: `/plugins` in Cloud searches your installed ChatGPT plugins, and you can mention them with autocomplete.

## Source
Codex CLI rust-v0.177.0

## Assessment
The `/plugins` row in `src/pages/codex.html` (line 1014) says only "Browse, install, and manage marketplace plugins".

## Plan
Replace the `/plugins` description (line 1014) with:

```html
Browse, install, and manage marketplace plugins. As of rust-v0.177.0, <code>/plugins</code> in Cloud searches your installed ChatGPT plugins, and you can mention them with autocomplete.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `/plugins` row mentions Cloud search of installed ChatGPT plugins.
- [ ] The row mentions autocomplete mentions.
- [ ] New copy has no em dashes.
