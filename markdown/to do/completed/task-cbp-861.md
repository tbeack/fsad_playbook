# CBP-861 — Add `customHeadersHelper` to Notable settings.json Keys (v2.1.341)

## Summary
Claude Code v2.1.341 adds `customHeadersHelper`: a settings.json key that specifies a command to run to generate HTTP headers added to model requests. Useful for gateways that need a short-lived token (e.g. OAuth bearer tokens that expire).

## Assessment
The notable settings.json keys list in `src/pages/practices.html` does not mention `customHeadersHelper`. The existing `otelHeadersHelper` entry at line 618 covers telemetry token refresh, and the `Marketplace headersHelper` at line 2653 covers plugin catalog fetches — but neither covers this new gateway-request header feature.

## Plan
Add a new `<li>` entry after the `otelHeadersHelper` entry at line 618 in `src/pages/practices.html`.

Insert after:
```
<li style="margin-bottom:0.4rem;"><code>otelHeadersHelper</code> ...See Monitoring section.</li>
```

Insert:
```html
<li style="margin-bottom:0.4rem;"><code>customHeadersHelper</code> — Path to a command that adds HTTP headers to model requests. Run this when your gateway needs a short-lived token — the command output is merged into the request headers on each call. Distinct from <code>otelHeadersHelper</code> (which refreshes telemetry tokens) and MCP <code>headersHelper</code> (which mints tokens for catalog fetches) (v2.1.341).</li>
```

## Acceptance Criteria
- The `customHeadersHelper` entry appears in the notable settings.json keys list in the browser.
- The entry clearly distinguishes `customHeadersHelper` from `otelHeadersHelper` and MCP `headersHelper`.
