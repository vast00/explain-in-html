# explain-in-html — Claude Code plugin marketplace

Two skills for turning Claude Code answers into rich, self-contained HTML pages:

| Plugin | What it does |
|---|---|
| [`explain-in-html`](plugins/explain-in-html/) | Respond with a visual HTML page (diagrams, mockups, tables, multi-language switcher) instead of terminal text, and open it in the browser. |
| [`code-changes-report`](plugins/code-changes-report/) | Walk a reader through a branch / PR / diff as an HTML report — every file, every changed line, editor deep-links, why-first annotations. Built on `explain-in-html`. |

## Install

```
/plugin marketplace add vast00/explain-in-html
/plugin install explain-in-html@explain-in-html
/plugin install code-changes-report@explain-in-html   # also needs explain-in-html
```

`code-changes-report` renders through `explain-in-html` — install both if you want reports.

## Configuration

Both skills work with zero configuration. To customize (output directory, language, theme,
editor deep-link scheme, report mode), create a settings file — per project in
`<project>/.claude/`, or globally in `~/.claude/`:

- `.claude/explain-in-html.local.md` — see [plugins/explain-in-html/README.md](plugins/explain-in-html/README.md)
- `.claude/code-changes-report.local.md` — see [plugins/code-changes-report/README.md](plugins/code-changes-report/README.md)

Project-level settings override user-level; anything unset falls back to sensible defaults.
Add `.claude/*.local.md` to your project's `.gitignore` — these files are personal.

## License

MIT
