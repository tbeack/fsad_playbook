# CBP-888: Add OTel export through a managed gateway (rust-v0.177.0)

## Summary
rust-v0.177.0: Codex can export OpenTelemetry signals through your managed gateway with existing credentials.

## Source
Codex CLI rust-v0.177.0

## Assessment
The observability section in `src/pages/codex.html` (lines 1570 to 1590) shows `[otel]` config with a collector endpoint. It doesn't mention a managed gateway. The release notes name no config key, so the copy must not invent one.

## Plan
After the `[otel]` code block in the observability section (around line 1580), before "What gets traced", add:

```html
<p style="margin-top:1rem;"><strong>Export through a managed gateway (rust-v0.177.0):</strong> Codex can send OpenTelemetry signals through your managed gateway, using the credentials it already has.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The observability section mentions export through a managed gateway.
- [ ] No invented config key appears.
- [ ] New copy has no em dashes.
