# CBP-859 — [Claude] Add 64 KB frontmatter size limit to Frontmatter Reference (v2.1.340)

## Summary
Claude Code v2.1.340 added a 64 KB size limit on frontmatter for skills, commands, and agents from a project or plugin. Files that exceed this limit do not load. The `/status` command names the affected file.

## Assessment
The playbook's Frontmatter Reference section (practices.html around line 1214–1246) covers frontmatter key casing, boolean values, agent name constraints, and the `omitClaudeMd` option. There is no mention of a maximum frontmatter size. This is an important limit for skill authors who include large reference content in frontmatter.

## Plan
1. Read `src/pages/practices.html` lines 1240–1270 to see the existing frontmatter notes and their format.
2. Add a new `<p style="font-size:0.85rem; color:var(--text-secondary); margin-top:0.75rem;">` paragraph after the last existing frontmatter note (the `omitClaudeMd` or `Agent name constraint` paragraph), explaining the 64 KB limit.

### HTML pattern to follow
```html
<p style="font-size:0.85rem; color:var(--text-secondary); margin-top:0.75rem;"><strong>Frontmatter size limit (v2.1.340):</strong> Skills, commands, and agents loaded from a project or plugin do not load when their frontmatter block exceeds 64 KB. Run <code>/status</code> to see which files were rejected. Move large reference content to a separate file and <code>cat</code> it in the skill body, or trim the frontmatter to stay under the limit.</p>
```

## Acceptance Criteria
- The Frontmatter Reference section mentions the 64 KB limit for project/plugin skills.
- The note tells readers to use `/status` to find rejected files.
- The note offers a workaround (move content to a separate file).
- Version tag `(v2.1.340)` is included.
