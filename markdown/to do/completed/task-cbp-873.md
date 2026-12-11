# CBP-873: Add `permissions.webFetchAllowRulesSkipAsk` to Notable settings.json Keys (v2.1.345)

## Summary
v2.1.345 adds the managed setting `permissions.webFetchAllowRulesSkipAsk`. With it, Claude fetches the sites you allow without asking, even if a rule makes it ask about all others.

## Source
Claude Code v2.1.345

## Assessment
`src/pages/practices.html` has no entry for this key. The WebFetch rules item (line 662) is the closest related entry.

## Plan
After the "WebFetch rules do not gate Artifact reads" item (line 662), add:

```html
<li style="margin-bottom:0.4rem;"><code>permissions.webFetchAllowRulesSkipAsk</code>: Managed setting (v2.1.345). With it, Claude fetches the sites your allow rules list without asking, even if a rule makes it ask about all other sites.</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The Notable settings.json Keys list includes `permissions.webFetchAllowRulesSkipAsk`.
- [ ] The item says it's a managed setting.
- [ ] New copy has no em dashes.
