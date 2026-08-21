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
   Validate values the same way, at write time — never write a value that will misbehave later:
   - enum keys (`default_mode`, `editor`, `auto_open`): refuse anything outside the documented
     values and list them (e.g. `default_mode prod` → refuse, list `dev | share`);
     normalize obvious spellings (`yes`/`no` → `true`/`false`) rather than refusing them.
   - language keys (`default_language`, `languages`): map language names to standard codes
     ("日语" → `ja`); if no code can be determined, ask the user instead of guessing.
   - free-form keys (`theme`, `output_dir`, `editor_link_template`): any non-empty value is
     acceptable; no domain check.
2. Pick the level: the user file `~/.claude/explain-in-html.local.md` by default; the project
   file `.claude/explain-in-html.local.md` only when the user says the change is for this
   project. If the project file already overrides a key being changed at user level, point that
   out — the project value would keep winning there.
3. Edit only the requested keys in the file's YAML frontmatter: if the file doesn't exist,
   create it containing only the changed keys — never snapshot the defaults into it (written
   values override skill defaults forever, so copied defaults would freeze and shadow future
   ones); preserve every other key and any markdown body.
4. Confirm each changed key: new value, which file, and its effective result.

These rules are the single source for settings changes — conversational changes (the skill's
"Changing settings" section) follow this file too.
