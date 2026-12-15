# CBP-910: Add OTel HTTP retry/IPv6/basic-auth note (v2.1.347)

## Summary
v2.1.347 adds retries to OpenTelemetry exports over HTTP when the collector can't be reached, and support for IPv6 addresses and `user:password@` in endpoints.

## Source
Claude Code v2.1.347

## Assessment
The OpenTelemetry export section in `src/pages/practices.html` documents `OTEL_EXPORTER_OTLP_ENDPOINT` and related env vars but had no note on retry behavior or endpoint address formats.

## Plan
Add a new paragraph to the OpenTelemetry export section in `src/pages/practices.html`, right after the existing v2.1.282 startup-notice paragraph, covering HTTP retries, IPv6 addresses, and `user:password@` endpoint prefixes.

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The new paragraph notes HTTP export retries.
- [x] It notes IPv6 address support.
- [x] It notes `user:password@` endpoint support.
