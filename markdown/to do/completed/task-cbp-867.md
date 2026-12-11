# CBP-867: Update `/login` row: Workforce Identity, Entra ID, `claude auth login` redirect (v2.1.345)

## Summary
v2.1.345 adds Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in to `/login`, for orgs managed in the Enterprise Admin Console. It replaces gcloud or az. Workforce Identity admins must register a redirect address ending in `/gateway-sign-in/callback` before people update. `claude login` and `claude logout` now point to `claude auth login` and `claude auth logout`.

## Source
Claude Code v2.1.345

## Assessment
The `/login` row in `src/pages/practices.html` (line 1938) covers Console sign-in and short links up to v2.1.335. It doesn't mention Workforce Identity, Entra ID or the `claude login` change.

## Plan
Append to the end of the `/login` row description (line 1938):

```html
 As of v2.1.345, <code>/login</code> also offers Workforce Identity (Vertex AI) and Microsoft Entra ID (Foundry) sign-in for organizations in Anthropic's Enterprise Admin Console. It replaces gcloud or az. Workforce Identity admins must register the redirect address that ends in <code>/gateway-sign-in/callback</code> with their identity provider before people update, or sign-in fails. <code>claude login</code> and <code>claude logout</code> now point you to <code>claude auth login</code> and <code>claude auth logout</code> instead of starting a session.
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `/login` row names Workforce Identity and Microsoft Entra ID.
- [ ] The row tells admins to register the `/gateway-sign-in/callback` redirect address.
- [ ] The row says `claude login` and `claude logout` point to `claude auth login` and `claude auth logout`.
- [ ] New copy has no em dashes.
