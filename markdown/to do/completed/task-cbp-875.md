# CBP-875: Add sandbox note: invalid managed values now apply, sandbox runtime on PATH (v2.1.345)

## Summary
v2.1.345 has two sandbox changes. Managed `sandbox` settings with an invalid value are no longer ignored (breaking since v2.1.283); they can restrict commands or stop startup, and `claude doctor` lists most of them. The sandbox also looks for `@anthropic-ai/sandbox-runtime` on your PATH; if Java tools lose the network, reinstall it with `--prefix ~/.npm-global`.

## Source
Claude Code v2.1.345

## Assessment
The sandbox section in `src/pages/practices.html` (lines 2771 to 2807) covers settings keys but not either change.

## Plan
After the closing `</div>` of the sandbox settings table (line 2806), before the "Hardening env vars" paragraph, add:

```html
<p style="font-size:0.85rem; color:var(--text-secondary); margin-top:0.75rem;"><strong>Invalid managed sandbox values now apply (v2.1.345, breaking since v2.1.283):</strong> Claude Code no longer ignores a managed <code>sandbox</code> setting that holds an invalid value. Such a value can restrict commands or stop startup. Run <code>claude doctor</code> to list most of them. The sandbox also looks for <code>@anthropic-ai/sandbox-runtime</code> on your PATH. If Java tools lose network access, reinstall it with <code>--prefix ~/.npm-global</code>.</p>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The sandbox section says invalid managed sandbox values now apply and names `claude doctor`.
- [ ] It names `@anthropic-ai/sandbox-runtime` and the `--prefix ~/.npm-global` reinstall.
- [ ] New copy has no em dashes.
