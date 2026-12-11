# CBP-876: Add OTel note: `canonical_model`, cost and context window, plugin load event (v2.1.345)

## Summary
v2.1.345 adds to OpenTelemetry: `canonical_model`, which names a model the same way on every provider; each request's cost and context window size; and an event for plugins that don't load.

## Source
Claude Code v2.1.345

## Assessment
The Metrics collapsible in `src/pages/practices.html` (lines 3985 to 4006) lists metrics and attributes up to v2.1.317. It doesn't mention these additions. The changelog names only `canonical_model`, so the new copy must not invent other attribute or event names.

## Plan
After the "As of v2.1.317, metrics, events, and trace spans also carry..." paragraph (line 4005), add:

```html
<p style="margin-top:0.5rem; font-size:0.88rem; color:var(--text-secondary);">As of v2.1.345, telemetry adds <code>canonical_model</code>, which names a model the same way on every provider. It also reports each request's cost and context window size, and sends an event when a plugin doesn't load.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The Metrics section names `canonical_model`.
- [ ] It mentions per-request cost, context window size, and the plugin load event in words.
- [ ] No invented attribute or event names appear.
- [ ] New copy has no em dashes.
