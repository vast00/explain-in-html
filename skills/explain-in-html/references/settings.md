# Viewing and changing settings

The keys, their defaults, and the resolution order (project file → user file → defaults) are
defined in SKILL.md's Settings section — this file defines how to view and change them.

## The `settings` option (structured form)

When the skill is invoked with an argument line starting with `settings`, parse it as:

```
settings                            view every key: effective value + source
settings <key>                      view that one key
settings <key> <value>              set the key (user file by default)
settings <key> <value> --project    set the key in the project file
settings unset <key> [--project]    remove the key so it falls back to the next level
```

Apply the same value validation and edit rules as below. An argument line after `settings` that
doesn't match these forms — and any request without the `settings` keyword — is a
natural-language request; handle it with the rules below. Natural language works everywhere:
in plain conversation without invoking the skill, and as the invocation argument.

**Viewing** (the user asks what the current settings are): show every key with its effective
value and where that value comes from (project file / user file / default). Then ask whether
they want to change anything.

**Changing** (the user asks for a change — `key value` pairs or natural language, e.g. "default
language to Chinese", "以后报告放到 ~/reports", "链接改用 cursor"):

1. Map the request onto the known keys; for an unknown key, refuse and list the valid keys.
   Validate values the same way, at write time — never write a value that will misbehave later:
   - enum keys (`default_mode`, `editor`, `auto_open`): refuse anything outside the documented
     values and list them (e.g. `default_mode prod` → refuse, list `dev | share`);
     normalize obvious spellings (`yes`/`no` → `true`/`false`) rather than refusing them.
   - language keys (`default_language`, `languages`): `auto` is a valid value for both;
     otherwise map language names to BCP 47 tags in their minimal form — the primary
     language subtag alone ("日语" → `ja`, "English" → `en`), adding a script subtag only
     when the writing system needs distinguishing; when that is ambiguous ("中文" →
     `zh-Hans` or `zh-Hant`?) or no tag can be determined, ask the user instead of
     guessing.
   - free-form keys (`theme`, `output_dir`, `editor_link_template`): any non-empty value is
     acceptable; no domain check.
2. Pick the level: the user file `~/.explain-in-html/config.yaml` by default; the project
   file `.explain-in-html/config.local.yaml` only when the user says the change is for this
   project. If the project file already overrides a key being changed at user level, point that
   out — the project value would keep winning there.
3. Edit only the requested keys: if the file doesn't exist, create it (and its directory)
   containing only the changed keys — never snapshot the defaults into it (written
   values override skill defaults forever, so copied defaults would freeze and shadow future
   ones); preserve every other key and any comments.
4. Confirm each changed key: new value, which file, and its effective result.
