# code-changes-report

Generate a self-contained HTML report that walks a reader through a branch / PR / commit's code
changes — file-by-file and end-to-end — so the author or a reviewer actually understands the
change, not just sees a file list. Every changed line is shown, key files are badged, each file
deep-links into your editor, and annotations explain *why* a line is in the change, not what it
does.

Two modes — they are [`explain-in-html`](../explain-in-html/)'s Dev / Share modes, plus
report-specific behavior:

- **Dev mode** (default) — the author's private report: single language, absolute local editor
  links, commit context where it helps.
- **Share mode** — shareable: multi-language switchable page, personal paths scrubbed, relative
  links with an on-page "your repo root" input box, commit-free.

**Requires the [`explain-in-html`](../explain-in-html/) plugin** — it owns the rendering shell
(output directory, theme, editor-link scheme, browser opening, Dev/Share mode semantics,
language behavior). Install both.

This skill is manual-only (`disable-model-invocation: true`): run it by naming it or via
`/code-changes-report`. Remove that frontmatter line in `skills/code-changes-report/SKILL.md`
if you want Claude to trigger it on its own.

## Configuration

Works with zero configuration. To customize, create `.claude/code-changes-report.local.md` in a
project or `~/.claude/code-changes-report.local.md` globally (project overrides user). All keys
optional:

```markdown
---
default_mode: dev    # "dev" | "share" — mode when you don't specify one
---
```

Everything else (output directory, theme, editor scheme, auto-open, languages) is configured in
`explain-in-html`'s settings file — see its README.

You don't have to edit these files by hand: ask in conversation ("default to share reports") or
run `/code-changes-report:settings` to view or change them.

## Install

```
/plugin marketplace add vast00/explain-in-html
/plugin install explain-in-html@explain-in-html
/plugin install code-changes-report@explain-in-html
```
