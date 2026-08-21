# explain-in-html

This extension provides two skills. When a request matches one, read its SKILL.md and follow it exactly.

- `skills/explain-in-html/SKILL.md` — respond with a rich, self-contained HTML page (diagrams, mockups, tables, multi-language switching) instead of terminal text, and open it in the browser. Use it whenever the user asks to "explain in HTML", "show me in a page", "in html", or wants any response rendered as a visual HTML page — and when the user wants to view or change this plugin's settings.
- `skills/code-changes-report/SKILL.md` — walk a reader through a branch / PR / diff as an HTML report: every file, every changed line with real source line numbers, editor deep-links, why-first annotations. Use it only when the subject is an actual code change. It renders through the explain-in-html skill.
