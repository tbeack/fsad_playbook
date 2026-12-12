# CBP-893: Add `OTEL_LOG_SYSTEM_PROMPTS` to Distributed Traces bullets (v2.1.346)

## Summary
v2.1.346 adds `OTEL_LOG_SYSTEM_PROMPTS`, which puts custom and appended system prompts on OpenTelemetry trace spans in terminal and SDK sessions. Off by default.

## Source
Claude Code v2.1.346

## Assessment
The Distributed Traces (Beta) section of `src/pages/practices.html` has a bullet list of content opt-ins (`OTEL_LOG_TOOL_CONTENT`, etc.). It had no entry for system prompts.

## Plan
Add a bullet to the Distributed Traces (Beta) section's list in `src/pages/practices.html`, after the `OTEL_LOG_TOOL_CONTENT` bullet:

```html
<li><code>OTEL_LOG_SYSTEM_PROMPTS=1</code> &mdash; puts your custom and appended system prompts on trace spans, in terminal and SDK sessions. Off by default, like the other content opt-ins above (v2.1.346).</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [x] The Distributed Traces section lists `OTEL_LOG_SYSTEM_PROMPTS`.
- [x] The bullet says it is off by default.
- [x] New copy has no em dashes.
