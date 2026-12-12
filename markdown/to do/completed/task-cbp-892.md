# CBP-892: Update OTel trace-span note: request settings, tool names, failed-turn error status (v2.1.346)

## Summary
v2.1.346 adds `error.type`, request settings and tool names to OpenTelemetry trace spans, and failed turns now have the status `error` on their span, so dashboards and alerts that count span status may start counting turns they didn't before.

## Source
Claude Code v2.1.346

## Assessment
The Events & Logs section of `src/pages/practices.html` has a paragraph (added for v2.1.300) describing GenAI semconv attributes on trace spans, including an earlier `error.type` addition. It doesn't mention the new request-settings/tool-names attributes or the failed-turn status change.

## Plan
Add a new paragraph in `src/pages/practices.html`, right after the existing v2.1.300 trace-span paragraph in the Events & Logs section:

```html
<p style="font-size:0.82rem; color:var(--text-secondary); margin-top:0.5rem; margin-bottom:0;">As of v2.1.346, spans also carry the request's settings and the names of the tools offered to the model, and get <code>error.type</code> more broadly. A failed turn now has the status <code>error</code> on its span, so check dashboards and alerts that count span status, since they may start counting turns they didn't before.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Events & Logs section notes request settings and tool names on spans.
- [x] The section warns that failed turns now get an `error` span status.
- [x] New copy has no em dashes.
