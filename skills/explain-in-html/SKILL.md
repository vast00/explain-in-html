---
name: explain-in-html
description: Respond with a rich HTML page instead of plain text, then open it in the browser. Use this skill whenever the user asks to "explain in HTML", "respond in HTML", "show me in a page", "make an HTML for this", "in html", or wants any response rendered as a visual HTML page. Works for any content — explanations, summaries, comparisons, research findings, code walkthroughs, lists, or any information that benefits from richer formatting than terminal text. Also use it when the user wants to view or change this skill's settings (output directory, default mode, languages, theme, editor links).
allowed-tools: Read(~/.explain-in-html/config.yaml)
---

# Respond in HTML

Render the response as a self-contained HTML file and open it in the browser.

## Settings

This skill is configurable. Settings resolve in this order (first match wins per key):

1. Project settings: `.explain-in-html/config.local.yaml` in the current project root
2. User settings: `~/.explain-in-html/config.yaml`
3. The defaults below

Both files are read when this skill loads; what each holds right now is shown here. Use it
as shown — do not read the files again.

Project settings:

!`cat .explain-in-html/config.local.yaml 2>/dev/null || echo "(no file)"`

User settings:

!`cat ~/.explain-in-html/config.yaml 2>/dev/null || echo "(no file)"`

Where one of the two shows a command instead of a file's content, it was not filled in: run
that command once and use its output. A setting changed later in this conversation replaces
what is shown here.

A settings file is plain YAML:

```yaml
output_dir: ~/.explain-in-html/reports # where generated pages are written
auto_open: true                        # open the page in the browser when done
default_mode: dev                      # "dev" | "share" — see "Two modes — Dev and Share"
default_language: auto                 # language of the page when the user gives no signal:
                                       #   "auto" = the language the user is conversing in,
                                       #   or a fixed BCP 47 language tag — primary
                                       #   language subtag, plus a script subtag only
                                       #   when the writing system needs distinguishing
                                       #   ("en", "ja", "zh-Hans", "zh-Hant", …)
languages: auto                        # the language set used when the user asks for a
                                       # multi-language / switchable page without naming
                                       # the languages: "auto" = the language the user is
                                       # conversing in plus "en" (deduped — just "en"
                                       # when conversing in English), or an explicit
                                       # list (e.g. ["en", "ja", "zh-Hans"])
theme: dark                            # free-form: "dark" (default) and "light" are the
                                       # built-in conventions; any style description works
                                       # (e.g. "solarized", "high-contrast", "newspaper")
editor: vscode                         # editor for file deep-links:
                                       #   "vscode" | "vscode-insiders" | "vscodium" |
                                       #   "cursor" | "windsurf" | "idea" | "phpstorm" |
                                       #   "webstorm" | "goland" | "clion" |
                                       #   "none" | "custom"
editor_link_template: ""               # only for editor: custom — a URL template with
                                       # {path} and {line} placeholders, e.g.
                                       #   "myeditor://open?file={path}&line={line}"
```

Every key is optional; an absent key means its default. If neither file exists, use all
defaults — never fail because settings are missing.

### Viewing and changing settings

The user views and changes these settings themselves — never send them off to edit files by
hand. Three entry points, all defined in `references/settings.md` in this skill's directory
(the structured `settings` option grammar, level selection, value validation, and edit rules
live there, and only there):

1. natural language in plain conversation ("from now on default to Chinese", "以后报告放到
   ~/reports") — no skill invocation needed;
2. natural language as the skill's invocation argument;
3. the structured `settings` option as the invocation argument (`settings`,
   `settings <key> <value>`, `settings unset <key>`, `--project`).

A one-off request ("this time in English") is not a settings change — apply it to the current
page only.

## Workflow

1. Resolve settings (above). Expand `~` in `output_dir` yourself before using it.
2. Write the HTML file to `<output_dir>/<descriptive-name>.html` (create the directory
   if it doesn't exist).
3. If `auto_open` is true, open it with the platform's opener:
   - macOS: `open <file>`
   - Linux: `xdg-open <file>`
   - Windows: `start "" <file>` (or `explorer.exe <file>` from WSL)

## Two modes — Dev and Share

Every page is produced in one of two modes. Each mode has a default language shape — Dev
defaults to a single language, Share defaults to a multi-language switchable page — but that
is a default, not a law: when the user explicitly asks for another combination (a shareable
single-language page, a Dev page in two languages), follow what they asked for. The mode's
other properties (links, local traces, environment) always stay with the mode.

Pick the mode by judging the user's signals:

- audience words — "shareable", "for the team", "for reviewers" ⇒ Share; "just for me",
  "private" ⇒ Dev;
- language shape — several languages / "multi-language" / "all languages" ⇒ Share by default;
  a single language ⇒ Dev by default.

When signals point different ways there is no fixed precedence — judge the request's overall
intent, and whatever the user explicitly specified wins. With no signal at all, follow
`default_mode` (factory default: `dev`).

| | **Dev mode** (private, default) | **Share mode** (shareable) |
|---|---|---|
| Audience | the user, on this machine | anyone — teammates, a sharing service, a sandboxed viewer |
| Language (default shape) | single language per the Language rules below | multi-language switchable page: the `languages` set, or the languages the user names |
| File links | direct editor deep-links with absolute local paths | configurable links: relative paths + an on-page base-path input the reader sets |
| Local traces | allowed (it's local) | none — no personal paths, usernames, home directories, or machine-specific values anywhere; verify zero leaks before declaring done |
| Environment | assumes this machine | assumes nothing: the page must survive a sandboxed viewer (e.g. an iframe) where scripts, storage APIs, or custom URL schemes may be unavailable — core content and language switching still work |

**Share-mode links**: render file references as repo-relative paths, plus one input box on the
page where the reader types their own absolute repo root; the editor deep-links are composed from
that base and update live as the reader types. Keep it self-contained (inline JS, guarded); when
scripts can't run, the relative path must still read as plain text so the reference stays usable.

## Language

The point of this skill is a page the reader actually wants to read, so the language has to fit the reader.

- **In Dev mode with no language signal**, follow `default_language`: with `auto`, write the
  whole page — headings, body, captions, table labels — in the language the user has been
  conversing in; with a fixed language code, always use that language.
- **Naming a language always wins.** If the user names a language ("explain in English",
  "日本語で", "用中文"), produce the page in that language instead. With `default_language:
  auto` the conversing language is itself the signal; with a fixed code, the fixed code wins
  over the conversing language — only naming a language overrides it.
- **A multi-language request defaults to Share mode, and a Share page is multi-language by
  default** (the mode↔language defaults in "Two modes — Dev and Share"; the user's explicit
  specification overrides either side). When the page is multi-language: if the user asks for
  the page "in N languages" and names them, use those; otherwise use the `languages` setting.
  Include the same content in
  every language within the single HTML file, and let the reader switch with a button. Show one
  language at a time and keep the content identical across languages. Lay out the page, the
  switcher, and every element however fits the content — don't follow any fixed format. Just
  preserve these behaviors:
  - **Always reachable** — the language buttons stay visible no matter how far the reader scrolls, so they can switch at any point.
  - **Switching never moves anything** — changing language must not shift the layout or scroll position. The reader stays looking at the exact same place, only the words change, even when one language's text is longer or shorter than another's. (Keeping each text's variants in the same place and revealing only the active one is what gives this; how you do it is up to you.)
  - **Remembers the choice** — once the reader picks a language, the page keeps showing it on refresh, on reopen, and even if the file is later regenerated. Persist the choice in three places and resolve it on load in this order: **URL anchor (`#lang=…`, so it's bookmarkable/shareable) → `localStorage` (key `explain_html_lang`) → cookie (`explain_html_lang`, ~1-year expiry) → the first language in the page's language list.** On every switch, write the choice to all three. Fall back to the page's first language when none is present or the stored value isn't one of this page's languages.
  - **In-page anchors must not destroy the language hash** — TOC and section links share the URL fragment with `#lang=…`: when scripts are available, intercept anchor clicks and scroll programmatically (or write a combined hash the resolver accepts, e.g. `#lang=ja&sec=…`); without scripts there is nothing to preserve — hash persistence is itself a script enhancement.
  - **Switching runs on CSS alone** — switching is core function, not an enhancement: implement it in pure CSS so it keeps working even when no script can run at all.
  - **JavaScript only enhances, and every enhancement fails safely** — scripts only add extras on top (persisting the choice, restoring it, deep-linking); guard every access individually so an unavailable or throwing capability degrades silently on its own, never taking down switching or the rest of the page.
- Code, identifiers, file paths, and API names stay as-is in any language — only translate the prose around them.

## Show it, don't just write it

The whole reason to answer in HTML instead of terminal text is that a browser can *show* things terminal text cannot: drawn shapes, rendered UI, side-by-side layouts, position, color, area. A page that uses none of this is wasting the medium. The common failure mode is a text document wearing CSS — styled cards, color-coded step lists, polished headings — which, however pretty, is still linear text the reader must parse line by line, rebuilding the structure in their head. Good visuals do that rebuilding for them.

So before writing any HTML, look at each piece of content and ask: what is the most direct way to *show* this? The answer differs by content, and the range of forms is wide open. Some illustrations of what it can mean (inspiration, not a fixed menu):

- Content with spatial or relational structure — a flow between actors, a topology, a lifecycle, layers, a timeline — becomes a **drawn diagram** (usually inline SVG): boxes placed in meaningful zones, numbered arrows for order, color distinguishing kinds of paths (write vs read, happy vs error, dashed for optional or deliberately-absent), with a one-line caption decoding it.
- A discussion *about* UI becomes a **rendered mockup of that UI, in HTML itself** — simulate the screen. A difference between two designs or behaviors becomes two mockups side by side, or a before/after pair.
- Enumerable facts, feature matrices, per-item status genuinely belong in **tables** — a table whose rows and columns let the reader cross-reference is showing something; a table whose cells hold paragraphs is just hiding prose in a grid.
- Quantities become charts; comparisons become side-by-side panels; a sequence of interactions becomes a timeline or sequence drawing.

Invent whatever form fits — HTML can render nearly anything. Two signs the page is working:

- The reader gets the gist of the story from the visuals and their captions alone, before reading a single paragraph.
- The prose refers into the visuals ("the dashed path", "the right-hand mockup"), rather than the visuals merely decorating the prose.

Building a diagram or a mockup takes far more effort than emitting another styled list — spend that effort; it is most of the value of the page. It's a judgment call, not a quota: narrative still belongs in prose, and the question for each piece of content is simply whether the reader would benefit from *seeing* it rather than being told it.

## Rules

- All CSS must be inline in the HTML file — no external dependencies
- Follow the `theme` setting — it is free-form: `dark` (the default) = dark background, light text; `light` = light background, dark text; any other value is a style description — interpret it and design the page's colors and feel accordingly, keeping the page readable and self-contained
- Pick the right visual element for each piece of content (see "Show it, don't just write it" above): diagrams for structure, rendered mockups for UI, tables for cross-referenced facts, charts for quantities, code snippets for code, prose for narrative
- The file must be fully standalone and readable in any browser
- **Everything must be readable without horizontal scrolling.** Code blocks — and especially any explanatory annotations placed inside them — must wrap long lines to the container width; the reader never drags a horizontal scrollbar to finish reading a line. The one exception is content whose meaning depends on whitespace alignment (ASCII/box-drawing diagrams, column-aligned output): wrapping would destroy it, so that content alone may scroll sideways instead.
  - The reflex that breaks this rule: styling code as `white-space: pre` + `overflow-x: auto` — the "editor look". It feels natural for code and silently reintroduces the scrollbar. However you structure a code block, everything it carries — line numbers, per-line highlighting, annotations — must survive line wrapping and still read cleanly.
  - The same reflex with tables: a table too wide for the page, put inside a box that scrolls sideways. Let the cells wrap, or split the table.
  - This is settled when you write the page, not tested afterwards. Whether anything can scroll sideways is decided by the CSS you wrote, so read that. Do not render the page, take screenshots or drive a browser to check it: the reader opens it next and is not kept waiting.
- **When referencing files from the local repo, render each file path as a clickable editor link** that opens the file at a relevant line, using the scheme selected by the `editor` setting (see below). Make it visibly read as a link (not just monospace text); pick whatever styling fits the page's theme. With `editor: none`, render paths as plain monospace text instead. In Dev mode bake in absolute local paths; in Share mode compose the link from the reader's base-path input per "Two modes — Dev and Share".

### Editor deep-link format

The `editor` setting selects the URL scheme. Two link shapes cover the named editors:

| `editor` | Link format |
|---|---|
| `vscode` | `vscode://file/<absolute-path>:<line>[:<column>]` |
| `vscode-insiders` | `vscode-insiders://file/<absolute-path>:<line>[:<column>]` |
| `vscodium` | `vscodium://file/<absolute-path>:<line>[:<column>]` |
| `cursor` | `cursor://file/<absolute-path>:<line>[:<column>]` |
| `windsurf` | `windsurf://file/<absolute-path>:<line>[:<column>]` |
| `idea` (IntelliJ IDEA) | `idea://open?file=<absolute-path>&line=<line>` |
| `phpstorm` | `phpstorm://open?file=<absolute-path>&line=<line>` |
| `webstorm` | `webstorm://open?file=<absolute-path>&line=<line>` |
| `goland` | `goland://open?file=<absolute-path>&line=<line>` |
| `clion` | `clion://open?file=<absolute-path>&line=<line>` |
| `custom` | `editor_link_template` with `{path}` and `{line}` substituted |
| `none` | no links — plain monospace paths |

- In the `://file/` shape the path goes verbatim after `://file` — on macOS/Linux the leading `/` of the absolute path becomes the second `/` after `file` (e.g. `vscode://file/Users/me/repo/src/foo.ts:42`). On Windows use the drive-letter path (`vscode://file/C:/repo/src/foo.ts:42`). In the JetBrains `open?file=` shape the absolute path is the `file` query value.
- Always include a line number pointing at a meaningful location (a class, function, the relevant code section). Default to `:1` only when no specific line is more useful than the top of the file.
- Use the project's absolute path from the current working directory — don't use relative paths or `${HOME}`/`~` shorthand; editor URL handlers won't expand them.
