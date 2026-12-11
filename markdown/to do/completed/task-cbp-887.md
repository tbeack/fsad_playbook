# CBP-887: Update `/vim` row: counts and `P`, `X`, `S` (rust-v0.177.0)

## Summary
rust-v0.177.0: Vim mode takes numeric counts such as `3w` and `2dd`, and adds `P`, `X` and `S` bindings.

## Source
Codex CLI rust-v0.177.0

## Assessment
The `/vim` row in `src/pages/codex.html` (line 1025) covers the toggle and `vim_mode = true` only.

## Plan
Append to the end of the `/vim` row description (line 1025):

```html
 As of rust-v0.177.0, Vim mode takes counts such as <code>3w</code> and <code>2dd</code>, and adds the <code>P</code>, <code>X</code> and <code>S</code> bindings.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `/vim` row mentions counts with `3w` and `2dd` examples.
- [ ] The row names the `P`, `X` and `S` bindings.
- [ ] New copy has no em dashes.
