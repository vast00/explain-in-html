# explain-in-html

Respond with a rich, self-contained HTML page instead of plain text, then open it in the
browser. Triggers on requests like "explain in HTML", "show me in a page", "in html" — for any
content: explanations, comparisons, research findings, code walkthroughs.

The skill pushes for pages that *show* rather than tell: inline-SVG diagrams for flows and
topologies, rendered HTML mockups for UI discussions, cross-referencing tables, charts — not a
text document wearing CSS. Pages are fully standalone (inline CSS/JS, no external dependencies),
never scroll horizontally, and can carry a multi-language switcher that remembers the reader's
choice.

Two modes:

- **Dev mode** (default) — a page for yourself, on this machine: single language, editor
  deep-links with absolute local paths.
- **Share mode** — a page for anyone: multi-language switchable (your `languages` set, or the
  languages you name), no personal paths or machine-specific values, relative file links with an
  on-page "your repo root" input, and it survives sandboxed viewers where scripts or storage
  can't run.

Mode and language shape are linked by default: asking for several languages defaults to Share
mode, a single language defaults to Dev mode — but an explicit request wins (a shareable
single-language page is fine). Each mode's link and no-leak rules always stay with the mode.

## Configuration

Works with zero configuration. To customize, create `.claude/explain-in-html.local.md` in a
project (per-project settings) or `~/.claude/explain-in-html.local.md` (your global defaults).
Project overrides user; unset keys fall back to defaults. All keys are optional:

```markdown
---
output_dir: ~/explain-in-html-reports   # where generated pages are written
auto_open: true                     # open the page in the browser when done
default_mode: dev                   # "dev" | "share" — see Two modes above
default_language: auto              # "auto" = the language you converse in, or fixed: "en", "ja", "zh", …
languages: ["en"]                   # language set for "multi-language page" requests, e.g. ["en", "ja", "zh"]
theme: dark                         # free-form: "dark" (default), "light", or any style description ("solarized", "newspaper", …)
editor: vscode                      # deep-link scheme: "vscode" | "vscode-insiders" | "cursor" | "windsurf" | "none" | "custom"
editor_link_template: ""            # for editor: custom — e.g. "myeditor://open?file={path}&line={line}"
---
```

| Key | Default | Meaning |
|---|---|---|
| `output_dir` | `~/explain-in-html-reports` | Directory the HTML files are written to |
| `auto_open` | `true` | Open the generated page in your default browser |
| `default_mode` | `dev` | Mode when you don't specify one: `dev` (private) or `share` (shareable) |
| `default_language` | `auto` | Dev-mode page language when you give no signal; `auto` follows your conversation language |
| `languages` | `["en"]` | Languages of Share-mode / multi-language pages when you don't name them |
| `theme` | `dark` | Page look — `dark`, `light`, or any free-form style description |
| `editor` | `vscode` | Which editor file links open in (`none` = plain text paths) |
| `editor_link_template` | — | Custom link template with `{path}` / `{line}` placeholders |

You don't have to edit these files by hand: ask in conversation ("default the language to
Japanese", "以后放到 ~/reports") or run `/explain-in-html:settings` — no arguments shows the
effective settings and their sources; arguments apply a change.

Add `.claude/*.local.md` to your project's `.gitignore` — settings are personal.

## Install

```
/plugin marketplace add vast00/explain-in-html
/plugin install explain-in-html@explain-in-html
```
