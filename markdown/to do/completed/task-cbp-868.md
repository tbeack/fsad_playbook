# CBP-868: Update `/workflows` row: press `p` to resume (v2.1.345)

## Summary
v2.1.345 lets you resume a workflow that failed or that you stopped. Press `p` in `/workflows`. Agents that had finished don't run again.

## Source
Claude Code v2.1.345

## Assessment
The `/workflows` row in `src/pages/practices.html` (line 1855) covers v2.1.154 to v2.1.333. It doesn't mention resume.

## Plan
Append to the end of the `/workflows` row description (line 1855):

```html
 As of v2.1.345, press <code>p</code> in <code>/workflows</code> to resume a workflow that failed or that you stopped. Agents that already finished don't run again.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `/workflows` row says `p` resumes a failed or stopped workflow.
- [ ] The row says finished agents don't run again.
- [ ] New copy has no em dashes.
