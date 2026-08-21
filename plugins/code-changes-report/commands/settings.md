---
description: View or change code-changes-report settings (default report mode)
argument-hint: [key value, or a natural-language change]
---

# code-changes-report settings

Manage the settings defined by the `code-changes-report` skill: its own key is `default_mode`
("dev" | "share"), resolved project `.claude/code-changes-report.local.md` → user
`~/.claude/code-changes-report.local.md` → default `dev`.

**No arguments**: show the effective `default_mode` and where it comes from (project file / user
file / default), plus a pointer that all rendering settings (output dir, languages, theme,
editor links) live in `explain-in-html`'s settings. Then ask whether the user wants to change
anything.

**With arguments** (`$ARGUMENTS`): interpret them as a change request. If it targets
`default_mode`, apply it: user file by default, project file when the user says it's
project-specific; edit only that key in the YAML frontmatter, creating the file if missing and
preserving everything else; confirm the new value and its file. If it targets a rendering
setting (output dir, language, theme, editor), apply it to `explain-in-html`'s settings file
instead, following the rules in the `/explain-in-html:settings` command.
