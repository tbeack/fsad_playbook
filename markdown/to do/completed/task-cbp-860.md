# CBP-860 — [Claude] Add `managed.require_loaded_settings` Gateway setting (v2.1.340)

## Summary
Claude Code v2.1.340 adds `managed.require_loaded_settings` to Gateway settings. When set, the Gateway refuses requests from Claude Code sessions that have not loaded the organization's managed settings. This is useful for organizations that want to enforce policy compliance — sessions running without managed settings cannot use the gateway.

## Assessment
The playbook's Notable settings.json Keys section (practices.html around lines 619–670) covers many managed settings. There is no mention of `managed.require_loaded_settings`. This is a Gateway-specific security/enforcement setting that administrators will want to know about.

## Plan
1. Read `src/pages/practices.html` lines 618–675 to see the full settings bullets section and find the best location for this new entry.
2. Add a new `<li>` bullet for `managed.require_loaded_settings` near other Gateway-related or enforcement settings (near `allowManagedHooksOnly` or `requiredMinimumVersion`).
3. The bullet should explain the behavior: when set, the Gateway refuses requests from Claude Code sessions that have not loaded the org's managed settings — ensuring policy is applied before any gateway request is accepted.

### HTML pattern to follow
```html
<li style="margin-bottom:0.4rem;"><code>managed.require_loaded_settings</code> — Gateway setting. When set, the Gateway refuses requests from Claude Code sessions that have not loaded the organization's managed settings. Use to ensure policy is applied before any gateway request is accepted (v2.1.340).</li>
```

## Acceptance Criteria
- A new `managed.require_loaded_settings` bullet appears in the Notable settings.json Keys section.
- The bullet is placed near other Gateway or enforcement settings.
- The bullet explains that the Gateway refuses requests from sessions without loaded managed settings.
- Version tag `(v2.1.340)` is included.
