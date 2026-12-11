# CBP-857 — [Claude] Add `lockedEffortLevel` to Notable settings.json Keys (v2.1.340)

## Summary
Claude Code v2.1.340 adds `lockedEffortLevel` to managed settings. Admins can set this to lock the effort level for all sessions in their org — users cannot change it. This is distinct from `maxEffortLevel` (which caps the maximum but allows users to pick lower).

## Assessment
The playbook's Notable settings.json Keys section (practices.html) already covers `maxEffortLevel` at around line 657. There is no mention of `lockedEffortLevel`. This is a new managed setting that pairs with the existing `maxEffortLevel` bullet.

## Plan
1. Read `src/pages/practices.html` lines 655–665 to see the `maxEffortLevel` bullet and surrounding context.
2. Add a new `<li>` bullet for `lockedEffortLevel` immediately after the `maxEffortLevel` bullet.
3. The bullet should explain the difference: `lockedEffortLevel` pins the effort level for all org sessions (users cannot change it), while `maxEffortLevel` only caps the maximum.

### HTML pattern to follow
```html
<li style="margin-bottom:0.4rem;"><code>lockedEffortLevel</code> — Lock the effort level for all sessions in the org. Users cannot change the level — it is pinned at the value set here. Distinct from <code>maxEffortLevel</code> (which only caps the maximum; users can still pick lower). Set via org/MDM managed settings (v2.1.340).</li>
```

## Acceptance Criteria
- A new `lockedEffortLevel` bullet appears in the Notable settings.json Keys section.
- The bullet is placed near (after) the `maxEffortLevel` bullet.
- The bullet explains the difference between locked (pinned) and maxed (capped).
- Version tag `(v2.1.340)` is included.
