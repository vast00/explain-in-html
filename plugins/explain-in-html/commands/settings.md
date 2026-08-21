---
description: View or change explain-in-html settings (output dir, mode, languages, theme, editor links)
argument-hint: [key value, or a natural-language change]
---

# explain-in-html settings

Manage the settings defined by the `explain-in-html` skill. Read that skill's Settings section
first — it defines the key list, the defaults, and the resolution order (project
`.claude/explain-in-html.local.md` → user `~/.claude/explain-in-html.local.md` → defaults).

**No arguments**: show the current effective settings — every key with its effective value and
where that value comes from (project file / user file / default). Then ask whether the user
wants to change anything.

**With arguments** (`$ARGUMENTS`): interpret them as a change request — either `key value` pairs
or a natural-language description ("default language to Chinese", "reports under ~/reports",
"链接改用 cursor"). Then:

1. Map the request onto the known keys; for an unknown key, refuse and list the valid keys.
2. Pick the level: the user file `~/.claude/explain-in-html.local.md` by default; the project
   file `.claude/explain-in-html.local.md` only when the user says the change is for this
   project. If the project file already overrides a key being changed at user level, point that
   out — the project value would keep winning there.
3. Edit only the requested keys in the file's YAML frontmatter: if the file doesn't exist,
   create it containing only the changed keys — never snapshot the defaults into it; preserve
   every other key and any markdown body.
4. Confirm each changed key: new value, which file, and its effective result.
