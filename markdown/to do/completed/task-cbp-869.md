# CBP-869: Document `model` and `context_window.context_window_size` in hook input (v2.1.345)

## Summary
v2.1.345 adds `model` and `context_window.context_window_size` to the input that tool, permission and Stop hooks receive.

## Source
Claude Code v2.1.345

## Assessment
The hooks reference in `src/pages/practices.html` lists hook events in tables (lines 2068 to 2135). The `Stop` row (line 2078) names some input fields. No row mentions `model` or `context_window`.

## Plan
After the closing `</div>` of the "Tool & permission hooks" table (after line 2098), add:

```html
<p style="font-size:0.85rem; color:var(--text-secondary); margin-top:0.75rem;"><strong>Model and context window in hook input (v2.1.345):</strong> Tool, permission and <code>Stop</code> hooks now receive <code>model</code> and <code>context_window.context_window_size</code> in their input.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The hooks reference names `model` and `context_window.context_window_size` as hook input.
- [ ] The text keeps the source's scope: tool, permission and Stop hooks.
- [ ] New copy has no em dashes.
