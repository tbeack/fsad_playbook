# CBP-894: Add `cc_entrypoint` / `CLAUDE_CODE_ATTRIBUTION_HEADER` to Enterprise Configuration (v2.1.346)

## Summary
v2.1.346 adds `cc_entrypoint`, the name of the Claude Code app in use, to `metadata.user_id` in requests through an LLM gateway. `CLAUDE_CODE_ATTRIBUTION_HEADER=0` leaves it out.

## Source
Claude Code v2.1.346

## Assessment
The Enterprise Configuration section of `src/pages/practices.html` has a bullet list of gateway-related settings (multi-team segmentation, dynamic auth, cardinality control, survey re-opt-in). It had no entry for gateway request attribution.

## Plan
Add a bullet to the Enterprise Configuration section's list in `src/pages/practices.html`, after the "Survey re-opt-in" bullet:

```html
<li><strong>Entrypoint on gateway requests (v2.1.346)</strong> &mdash; requests sent through an LLM gateway now carry <code>cc_entrypoint</code>, the name of the Claude Code app in use, inside <code>metadata.user_id</code>. Set <code>CLAUDE_CODE_ATTRIBUTION_HEADER=0</code> to leave it out.</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Enterprise Configuration section names `cc_entrypoint` and `metadata.user_id`.
- [x] The bullet names `CLAUDE_CODE_ATTRIBUTION_HEADER=0` as the opt-out.
- [x] New copy has no em dashes.
