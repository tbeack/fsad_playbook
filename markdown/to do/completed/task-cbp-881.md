# CBP-881: Update `/fast` row and Remote Control list: usage credit notice, fast mode switch (v2.1.345)

## Summary
v2.1.345 shows subscribers a notice that fast mode draws from usage credits, at startup when it's on and in `/fast`. Remote Control also gets a Fast mode switch in the model menu at claude.ai/code, where fast mode is available (needs Claude Code v2.1.340 or later).

## Source
Claude Code v2.1.345

## Assessment
The `/fast` row in `src/pages/practices.html` (line 1834) doesn't mention the credit notice. The Remote Control list (lines 2502 to 2520) has a fast mode item from v2.1.271 but no model-menu switch.

## Plan
1. Append to the end of the `/fast` row description (line 1834):

```html
 As of v2.1.345, subscribers see a notice that fast mode draws from usage credits: at startup when it's on, and in <code>/fast</code>.
```

2. After the Remote Control item "Fast mode now works in Claude Code Remote sessions..." (line 2515), add:

```html
<li>The model menu at claude.ai/code shows a Fast mode switch in sessions where fast mode is available. The session needs Claude Code v2.1.340 or later (v2.1.345).</li>
```

Then run `python3 scripts/build-source.py` to confirm the build.

## Acceptance Criteria
- [ ] The `/fast` row mentions the usage credit notice for subscribers.
- [ ] The Remote Control list mentions the Fast mode switch at claude.ai/code.
- [ ] New copy has no em dashes.
