---
name: code-changes-report
description: >-
  Generate a self-contained HTML report that walks a reader through a branch / PR / commit's
  code changes — file-by-file and end-to-end — so the author or a reviewer can actually
  understand the change, not just see a file list. Covers the whole diff (source, tests,
  generated files), explains every changed component with the reasoning behind it, and links
  into the code. Produces a private "dev" report (links to local absolute paths) or a shareable
  "share" report (personal paths scrubbed, multi-language switchable). The skill fixes the
  GOALS and the explanation discipline, but deliberately leaves the visual format, layout, and
  styling to your judgment — design the page that best fits the change in front of you.
  Use whenever the user wants to explain, document, summarize, walk through, or review a
  PR / branch / diff / set of changes as an HTML page. Manual-only: run it explicitly via the
  /code-changes-report command (or by naming the skill).
disable-model-invocation: true
---

# Code changes report

Build a standalone HTML report of a code change — the kind a reviewer or the author can scroll
through, click a path to jump into the editor, and come away actually understanding *what changed
and why*. It is a code-aware HTML explainer.

This skill is opinionated about **what a good report must achieve and the discipline of explaining
a diff**, and intentionally silent about **how the page should look**. There is no template, no
required CSS, no fixed set of classes, colors, section markup, or code-presentation conventions.
You decide the layout, the visual language, the components, how code is highlighted, and where
structure or color earns its keep — designed for *this* change. Aim for a page that is legible,
navigable, and a pleasure to read; beyond that, use your judgment.

**Built on the `explain-in-html` skill — invoke it, don't re-implement it.** (It ships as the
`explain-in-html` plugin in the same marketplace; install both.) Use `explain-in-html` for the
rendering shell: settings resolution, where to write the file, opening it in the browser, the
self-contained / inline-assets requirement, the theme, the editor deep-link format, and the
Dev / Share mode semantics. Don't restate that here — read and follow that skill.

## Settings

Resolve settings in this order (first match wins per key): project
`.claude/code-changes-report.local.md` → user `~/.claude/code-changes-report.local.md` → the
defaults below. Rendering-level settings (output directory, theme, editor scheme, auto-open,
language behavior of the page shell) belong to `explain-in-html` and are configured there.

```markdown
---
default_mode: dev        # "dev" | "share" — which mode to produce when the user doesn't say
---
```

Every key is optional; missing file or key means the default. Never fail on absent settings.

When the user asks to change a default — in natural language ("以后默认出 share 报告") or via the
`/code-changes-report:settings` command — edit the settings file for them per `explain-in-html`'s
"Changing settings" rules (user file by default, project file when project-specific, touch only
the relevant keys); a rendering-level change goes to `explain-in-html`'s settings file instead.

## Two modes — Dev and Share (factory default: `dev`)

The modes are `explain-in-html`'s **Dev / Share modes** — that skill owns their shared meaning:
default language shapes (Dev: single language per its Language rules; Share: multi-language
switchable page; the user's explicit request can override either), editor links (Dev: baked-in
absolute local paths; Share: relative paths + the reader-supplied repo-root input box — don't
re-implement it), and Share's no-local-traces / sandbox-survival requirements. This skill adds
the report-specific differences:

| | **Dev mode** (private) | **Share mode** (shareable) |
|---|---|---|
| Audience | the author, navigating their own change | PR reviewers / teammates |
| Commit info | your judgment — see the commit-references note below | none — commit-free |
| Personal paths | present (it's local) | scrubbed — verify zero leaks |

**Default to the `default_mode` setting** — a dev report is the author's own report, so don't ask.
Switch to `share` when the user signals sharing / handoff / PR review ("shareable", "for reviewers",
"no personal paths"), and produce both when they ask for one of each. Only ask if the audience is
genuinely ambiguous. In every mode all real code, identifiers, and paths stay verbatim — language
choices govern prose and annotations only.

## Workflow

1. **Pin the scope — never infer it from the live working tree** (it may be on a different branch,
   or dirty, relative to what you're reporting). Resolve the base branch first: don't assume
   `develop` — detect the repo's default branch
   (`git -C <repo> symbolic-ref --short refs/remotes/origin/HEAD | sed 's@^origin/@@'`, else the
   first of `develop` / `main` / `master` that exists). If the user names a commit / ref / PR,
   scope to it with a three-dot (merge-base) diff and read each file's content *at that ref*
   (`git -C <repo> show <ref>:<path>`), not the working copy. Always state the ref + base you used
   so the scope is unambiguous.

2. **Gather the real diff.** From the repo root:
   - `git -C <repo> rev-parse --show-toplevel` — absolute root (dev-mode link base).
   - `git -C <repo> diff --stat $(git -C <repo> merge-base <base> <ref>)..<ref>` — every changed
     file and its line counts. **This is your checklist: account for all of them.**
   - `git -C <repo> log --oneline <base>..<ref>` — commits (dev mode only, for your own
     understanding; not report structure).
   - **Read the actual changed files at the pinned ref** so the code you show is faithful, not
     paraphrased. Don't trust your memory of the code — read it.

3. **Decide the structure for this change.** Group the changed files into whatever organization
   makes the change legible — architectural layers, modules, feature areas, request flow. There is
   no fixed taxonomy: pick what matches this repo and this change, and make the grouping visible to
   the reader. The report should read top-down: orient first (what is this change, end-to-end),
   then modules, then files, then the specific lines.

## What the report must do (the requirements)

These are the goals to hit. *How* you express each one in HTML is up to you.

- **Orient the reader end-to-end first.** Before the file-by-file detail, give a high-level picture
  of what the change does and how it flows through the system — trace one real path from entry to
  exit, and state the key design invariant if there is one. This is what makes it an explanation
  rather than a file dump. And don't stop at a single diagram: **varied, easy-to-scan visual forms
  are strongly encouraged** — flow diagrams, architecture maps, sequence/swimlane views, summary
  tables, whatever makes understanding fastest — especially for the overall picture and the
  end-to-end flows. Wherever a visual beats a paragraph, use the visual.

- **Cover the whole diff — reconcile every file.** Every file in `git diff --stat <base>..<ref>`
  must be accounted for: source files explained, test files covered, and auto-generated / lock
  files at least listed (never expand codegen output or lockfiles as code — list them so the count
  reconciles). State the total file count and confirm nothing is dropped.

- **Per file: responsibility, what changed, and how it's wired.** For each changed source file
  convey three things — what the file is *for*, what this change did to it, and how it connects to
  the rest of the system (who constructs it, who calls it, what it consumes, where it's
  registered; single-relationship observations like "only caller is `X`" are gold). Wiring is what
  turns a file list into an explanation. Mark newly added files as new.

- **Link every file into the editor.** Each file the report discusses links into the reader's
  editor (per `explain-in-html`'s deep-link format and its `editor` setting), pointing at the most
  relevant line — the changed function, the new class, the key export — not just line 1 by default.

- **Explain changed code at the right altitude — component first, lines sparingly.** When the
  change adds a whole method / class / function, the most important explanation is at the
  *component* level: state up front that the whole thing is new and what it's for — its role, when
  it runs, what it returns. Only then annotate the *few* lines inside that carry a real decision
  (a guard, a fallback, a non-obvious quirk). Leave mechanical lines bare. The failure mode to
  avoid: a new method whose every line is commented but whose overall purpose is never stated.

- **Conspicuously mark each file's key elements.** In every file — above all the large ones — the
  elements that carry the file must be annotated so they stand out at a glance: the outward-facing
  entry points (the exported function others call, the handler that gets registered, the class the
  DI container constructs) get a prominent comment identifying them as such — "this is the file's
  entry; everything below hangs off it". And not only entry points: the same prominent treatment
  goes to whatever is genuinely load-bearing in that file (the core state, the public API surface,
  the central dispatch). A reader scanning a big file must be able to spot its entry and its
  important parts immediately, without reading every line.

- **Annotate only what changed, and say *why*.** Comment the lines this change added or modified;
  leave pre-existing context clean (annotations on unchanged code are noise on a diff). **Place
  each annotation on its own line(s) directly above the code it explains — never trailing at
  end-of-line.** This one is fixed: above the line, a full what+why explanation has room to be a
  sentence or two; trailing comments crowd the code and get cut off when the block scrolls. (A tiny
  value clarification may trail; anything explaining *why* goes above.) Each annotation should
  *explain*, not label: what the thing is, that it's added/changed,
  and above all **why it exists / what it's for** — the reader can see *what* the code does from
  the code itself; what they can't recover is the rationale (a constraint, a platform quirk, a
  contract requirement, a deliberate divergence). And when relevant: who uses it.

  Two calibrated examples (content, not format):
  - Thin (bad): `// native → web`.
    Good: "Added: the native→web launch-push DOM event. Why: the platform hands launches to native,
    but all routing logic lives in web — this is the channel native uses to forward them. Dispatched
    by `injectLaunchEvent()`, consumed by `LaunchServiceImpl.start()`."
  - Thin (bad): `// no uuid`.
    Good: "Changed: id now from `nextLaunchId()`, not `uuid()`. Why: uuid v4 needs
    `crypto.getRandomValues`, which this JS runtime lacks — it threw on every launch. The
    id is just an internal launch↔ack token, so a counter+timestamp is enough."

  The bar: each annotation could be read aloud in a review and the listener would understand *why
  this line is in the change*. If it only restates the code, cut it or deepen it.

- **Show the real code, faithfully — and show every changed line.** Reproduce actual source (read
  it; don't paraphrase). **Every line the diff adds or modifies appears in the report — this is a
  fixed requirement, not a judgment call.** Trimming and eliding apply only to *unchanged*
  surrounding code; show enough of that context that the change reads in place, but don't dump
  whole unchanged files. For a brand-new file the entire file is the change, so show it in full.
  Complete means complete from the first draft: the real bodies — imports, types, guards, full
  function bodies that are part of the change — are all there, never elided or stubbed with `…`.
  The reader must never be able to open the actual source and find a changed line the report
  skipped. Faithfulness beats brevity. **Changed/added lines must stand out visually** — how you
  achieve the emphasis is your design choice, but the reader must be able to tell diff from
  context at a glance. Make code readable (e.g. syntax coloring) in whatever way you choose, but
  keep the page self-contained — no external highlighter libraries.

- **No phantom blank lines between rendered lines.** A code block renders exactly as compact as
  the real source: adjacent source lines (and an annotation with the code it explains) are
  adjacent on the page; a blank line appears only where the source has one. The way to get this:
  let exactly one mechanism produce line breaks in a block — preserved source newlines, or
  per-line block elements, never both stacked. Counterexamples: a `white-space: pre-wrap`
  container whose lines are also block-level elements separated by source newlines (each line
  breaks twice — the page renders double-spaced); per-line elements plus `<br>`s (same); and the
  inverse — with block-per-line, an empty element for a deliberate blank source line collapses to
  zero height and the blank line vanishes. When the first code block exists, check it rendered:
  as compact as the source, annotations touching their code.

- **Commit references — use judgment; don't let them take over.** The report explains the *final*
  state of the change, organized by component and architecture — as a default posture, per-line SHA
  tags and commit-by-commit section structure are noise that buries the explanation. But this is a
  judgment call, not a fixed quota: in `dev` mode there are times commit annotations genuinely help
  the author — especially when *updating* an existing report after new commits land, where marking
  which parts the new commits touched lets the author see what's new since they last read it.
  Decide based on what serves the reader in the situation. `share` mode stays commit-free (it's
  shared).

- **Make the architecture legible with visual structure.** Use grouping, color, headings, whatever
  serves the reader. Open each group with a short intro (what this module is + what the change did
  to it) so the report reads module → file → line. For a multi-module change, giving each module a
  consistent visual identity — so a reader can trace one module by eye through the overview and the
  files — is often powerful. You decide how many groupings, what they map to, and where visual cues
  pay off.

- **A persistent left-side table of contents.** The page has a sidebar navigation listing the
  groups and files, linking to each, and staying available while scrolling — so the reader always
  knows where they are and can jump anywhere. Its visual design is yours.

- **Mark the important files — in the sidebar AND in the body.** A 50-file diff has a handful of
  files that carry the heart of the change and a long tail of wiring/config/mechanical edits.
  Badge the key files in both the table of contents and their body sections, so a reader knows at
  a glance where to focus first.

- **Every file section is collapsible.** With every changed line rendered, pages get long — each
  file's section must collapse/expand (inline JS, self-contained) so the reader can fold what
  they're done with and keep the page navigable. Sensible default states are your call (e.g. test
  or long mechanical blocks may start collapsed).

- **Cover tests and generated files.** Tests get explained too — what behavioral rules the cases
  lock in (each test name is a rule); show a few representative cases, not all of them. Generated /
  lock files just get listed (file, lines, why it changed) so the diff reconciles.

- **A "how to reason about this change" aid is welcome** — e.g. mapping cross-cutting concerns
  (validation, error handling, correlation, auth, routing, lifecycle) to where they live.
  Optional, but reviewers love it.

## Render and verify

- **Render via `explain-in-html`** — hand it your HTML; that skill owns settings resolution,
  writing the file, the self-contained requirement, the editor-link format, and opening it. Name
  files `<feature>-<mode>.html`.

- **Verify before declaring done:**
  - No horizontal scrolling (per `explain-in-html`'s rule — code reports are where it breaks:
    long source lines plus line numbers, diff emphasis, and annotations). Check that the *widest
    changed line* in the report wraps in place with all of those still reading cleanly.
  - Every file from the diff is represented (source / tests / generated). State the count.
  - Every changed *line* is present, not just every file — reconcile the code shown against the
    diff's per-file line counts.
  - `dev`: links carry the absolute repo root. `share`: personal paths scrubbed — grep the report for
    the local username, home directory, and machine-specific path prefixes; every count must be 0 —
    links are relative, and the reader can set their own base.
  - `share`: no commit-specific content anywhere — a quick `grep -Ei "commit|[0-9a-f]{7,}"` over the
    body catches strays.
  - The code shown is faithful, and the explanation discipline held (changed lines only,
    why-first, right altitude).

## Multi-language

A multi-language request defaults to a Share-mode report (`explain-in-html`'s mode↔language
defaults; the user's explicit specification wins) — follow that skill's language rules; it owns
how languages are presented and handled. The one requirement this skill adds: across
languages, all real code, file paths, and editor links stay identical — only natural-language text
differs.

## When iterating

If the user says "update", re-run the diff/commits and surgically revise the affected parts — the
counts, the overview, the relevant files — rather than regenerating blindly.
