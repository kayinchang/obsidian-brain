---
name: obsidian-brain
description: A lightweight, single-machine Karpathy-style "compile, don't retrieve" second brain for Obsidian. Captures raw sources into an immutable raw/ folder, then compiles them into interlinked wiki pages (topics / entities / concepts) with per-page coverage and time-decay so old claims never silently harden into fact. No approval gate, no cloud, no API keys - you drive it. Subcommands - /obsidian-brain init | capture | compile | query | lint.
when_to_use: When you want a personal knowledge base where the LLM does the synthesis work - read articles/notes once into raw/, compile them into a queryable Obsidian wiki, then ask questions answered from the compiled pages (grounded, no hallucination) instead of re-reading sources. Manual / on-demand - invoked via /obsidian-brain; it never auto-triggers.
argument-hint: "init | capture <file-or-text> | compile | query <question> | lint"
disable-model-invocation: true
allowed-tools: Read Write Edit Glob Grep Bash
license: MIT
metadata:
  author: claude-config (Kayin)
  base: ussumant/llm-wiki-compiler (MIT)
  borrows:
    - ussumant/llm-wiki-compiler   # compile algorithm, per-section coverage, time-decay, concept auto-discovery, article_sections config
    - Kayin-Obsidian SCHEMA        # contested flag, paragraph-level provenance, basename wikilinks, ~200-line split
    - lewislulu/llm-wiki-skill     # per-day log files (scale-friendly vs a single append-only log)
---

# Obsidian Brain

A personal, single-machine second brain that follows Karpathy's **"compile, don't
retrieve"** pattern: `raw/` holds immutable sources, the LLM **compiles** them into
interlinked Obsidian wiki pages, and queries read the **compiled wiki** (grounded,
no hallucination). Knowledge compounds as you add sources.

**This is the deliberately simple, lightweight version** - one machine, plaintext
vault, no approval gate, no encryption, no scheduler, no cloud, no API keys. You
decide when it runs. (It is the opposite of a gated/encrypted multi-machine system;
if you need those, that is a different, heavier project.)

**Manual / on-demand only** (`disable-model-invocation: true`): it never auto-runs.
You invoke it with `/obsidian-brain <subcommand>`.

## What makes it not-fragile at scale

A second brain only gets bigger. The anti-fragility lives in the prompt (fixed
cost), not in per-page ceremony:

- **Per-page `coverage`** (objective, from independent source count) tells a reader
  - human or agent - when to trust the page vs. fall back to `raw/`.
- **Time-decay**: every claim is calibrated against its source date; aging claims
  get `[as of YYYY-MM]`, stale ones get `⚠️`, conflicts prefer the newer source.
  Old conclusions never silently become "fact".
- **Concept auto-discovery**: cross-cutting patterns spanning 3+ topics become
  interpretive `concepts/` pages, so the brain self-organizes as it grows.
- **Per-day logs** (`log/YYYYMMDD.md`) and a keyword-aliased `INDEX.md` keep the
  catalog and history from collapsing into one giant file.

## Vault layout

```
<vault>/                       # an Obsidian vault folder (single machine)
  .obsidian-brain.json         # config: sources, output, sections, link style
  schema.md                    # human-editable structure (topics, concepts, conventions)
                               #   -> read before every compile; YOU edit this to steer it
  raw/                         # Layer 1: immutable captured sources (text-only .md). READ-ONLY after capture.
  wiki/                        # Layer 2: the compiled wiki - the ONLY place compile writes pages
    topics/   entities/   concepts/
    INDEX.md                   # catalog with keyword aliases (regenerated each compile)
  log/
    YYYYMMDD.md                # one append-only log file per day
  .compile-state.json          # incremental-compile bookkeeping
```

There is **no `intake`/approval branch** - pages are written directly. `raw/` is
never edited after capture (corrections go in `wiki/`).

---

## Subcommands

Parse `$ARGUMENTS`: the first word is the subcommand. Resolve the vault by reading
`.obsidian-brain.json` from the current directory (or the nearest parent). If none
exists and the subcommand is not `init`, tell the user to run `/obsidian-brain init`.

### `init` - set up a vault

Conversational but short. Ask **one question at a time**, then scaffold.

1. **Where is the vault?** (default: current directory). It should be an Obsidian
   vault folder; if it is not one yet, that is fine - Obsidian can open it later.
2. **What is this brain called?** (free text; used in `INDEX.md` title).
3. **Article structure** - offer the default sections (below) or let the user
   add/rename/remove. Always keep `Summary` first and `Sources` last.

Then write:
- `.obsidian-brain.json` (see Templates), with the chosen `article_sections`.
- `schema.md` from the schema template.
- Create `raw/`, `wiki/topics/`, `wiki/entities/`, `wiki/concepts/`, `log/`.
- Empty `.compile-state.json` (`{"last_compiled": null, "topics": [], "sources": []}`).

Report the created layout and tell the user the loop: `capture` -> `compile` -> `query`.

### `capture <file-or-text>` - add one source to `raw/`

Capture is **light and local** - it does not fetch from the network and does not
fetch behind paywalls. It just lands a durable, text-only source in `raw/`.

1. Determine the input:
   - **A local `.md` file** -> read it.
   - **A local non-markdown file (PDF/DOCX/...) or a URL** -> this skill does NOT
     convert binaries or fetch URLs itself. Tell the user to convert first with
     `/markitdown <file-or-url>` (the companion skill) and then `capture` the
     resulting `.md`. Offer to chain it if they confirm.
   - **Pasted text** -> use it directly.
2. Ask for **context** if not given: *"What should I pay attention to - why does
   this matter to you?"* Treat the context as part of the source, not a transient
   instruction.
3. Derive a filename: a short lowercase-kebab slug, or a Chinese name if the user
   prefers (single-machine Obsidian handles non-ASCII filenames fine). Be
   consistent within a vault. If the slug exists, append `-2`, `-3`, ...
4. Write `raw/<slug>.md` using the captured-source template (frontmatter +
   context + extracted content). Extract `source_date` if discoverable (frontmatter
   date / dateline / "unknown").
5. **Never overwrite an existing `raw/` file.** Print the path and remind: run
   `/obsidian-brain compile` to fold it into the wiki.

### `compile` - build/refresh the wiki

The core algorithm. Runs over `raw/`; writes only under `wiki/` + `log/` + state.

**Phase 0 - Read structure.** Read `schema.md` (topic list, concept list, naming
conventions, article structure) and `.compile-state.json`. The human may have
edited `schema.md` between runs - respect it.

**Phase 1 - Scan.** Glob `raw/**/*.md`. Compare against `.compile-state.json` to
find new/changed sources. First run: treat all as new.

**Phase 2 - Classify + date.** For each source, read its path, title, and first
~500 chars. Extract **`source_date`** (frontmatter `source_date`/`date` > dateline
in body > "undated"). Classify into one or more topics/entities; **prefer existing
slugs** from `schema.md` to avoid near-duplicates. Mark each topic **time-sensitive**
(fast-moving: tech, tools, market/GTM, tactics - default when unsure) or **stable**
(reference, history, personal). Group 3+ unclassified sources sharing a theme into
a new topic.

**Phase 3 - Compile topic/entity pages.** For each affected topic/entity, read
**all** its sources (full context, not just changed ones) and write
`wiki/topics/<slug>.md` (or `wiki/entities/<slug>.md`) using the sections from
`article_sections` in config. Rules:
- Fill every section with specific facts - no placeholders.
- `Summary` is a standalone briefing (understandable without reading any source).
- **`coverage` (page-level frontmatter)**, from the count of *independent* sources:
  `high` = 5+, `medium` = 2-4, `low` = 0-1. This is the objective trust signal.
  *(Optional, off by default: per-section `[coverage: ... -- N sources]` tags when a
  page is large and uneven - enable it in `schema.md` if you want that granularity.)*
- **`confidence`** (optional) is the subjective judgment, **anchored to `coverage`
  and only ever downgraded** from it (e.g. one-sided sourcing, weak evidence). Do
  not invent a confidence above coverage.
- **Time-decay** (use `source_date`; thresholds: time-sensitive 6mo aging / 18mo
  stale; stable 24mo / 48mo):
  - `Summary` of time-sensitive topics leads with the source date range; do not
    blend old and new claims as equal.
  - Timeline / decisions: newest first, date-prefixed; prefix stale bullets with
    `⚠️ [YYYY-MM, may be stale]`.
  - When a page rests mostly on aging sources, add `[as of YYYY-MM]` (median date)
    after the title.
  - Conflicting sources where one is materially newer: prefer the newer synthesis
    and note the shift; set `contested: true` if the conflict is unresolved.
  - **Never delete stale content** - flag / reorder / annotate. The wiki is a
    time-series artifact.
- **Links**: `[[wikilink]]` by **basename** (Obsidian resolves regardless of which
  `wiki/` subfolder the page is in). Minimum **2 outbound links** per page.
- **Provenance** (optional, recommended on pages synthesizing 3+ sources): append a
  footnote `^[raw/<source>.md]` to paragraphs whose claims come from a specific source.
- **Split** a page when it exceeds ~200 lines (into a folder
  `wiki/topics/<slug>/index.md` + per-aspect files, or by sub-topic).

You MAY compile independent topic pages in parallel with subagents. After all
return, **continue to Phase 3.5** in the parent - do not stop after Phase 3.

**Phase 3.5 - Concept discovery.** Read the topic pages and look for patterns in
**3+** topics (recurring decisions, a person/force across topics, an approach
evolving, a repeated failure). Update an existing concept if `schema.md` lists one;
otherwise create `wiki/concepts/<slug>.md` using the concept template. Concepts are
**interpretive** ("what does this pattern mean?"), not just factual. Don't force them.

**Phase 3.7 - Update `schema.md`.** Add any new topics/concepts with one-line
descriptions; append an Evolution Log entry (`{date}: added <slug> - <reason>`).
Never remove entries without flagging for the human.

**Phase 4 - Regenerate `wiki/INDEX.md`** (cheap - always do it). Topic table with
**keyword aliases** (alternate names/abbreviations someone might search), a concept
table, and a Recent Changes line. Aliases are what make a big wiki findable.

**Phase 5 - Log + state.** Append to `log/<YYYYMMDD>.md` (topics updated / new /
sources scanned). Update `.compile-state.json` (last_compiled, topics, source list).

Finish with a short summary: pages created/updated, sources scanned, unclassified
files, suggested new topics.

### `query <question>` - answer from the wiki

1. Read `wiki/INDEX.md` (and `schema.md` for cross-reference hints).
2. Pick the 1-3 most relevant pages; read them.
3. Answer with specific facts/dates, citing `(from: <page> > <section>)`. Respect
   `coverage`/`confidence`/`contested` - if a page is `low`/`contested`, say so and
   point to the `raw/` sources listed under Sources.
4. If the answer synthesizes something genuinely new across pages, offer to file it
   back (append to the most relevant page + log it). Otherwise don't.

If the wiki is empty, say so and suggest `capture` + `compile` first.

### `lint` - health check (read-mostly)

Read the wiki and report (do not auto-fix beyond regenerating `INDEX.md`):
- **Stale**: sources changed since `.compile-state.json` -> suggest `compile`.
- **Orphans**: pages whose `sources` files no longer exist, or with 0 sources.
- **Missing cross-refs**: topic pairs sharing 3+ sources but not linking each other.
- **Low coverage / contested**: list `coverage: low` and `contested: true` pages so
  weak claims don't harden into fact.
- **Time-decay**: pages whose median source date is past the stale threshold and
  lack a `⚠️`/`[as of]` marker.
- **Schema drift**: topics on disk not in `schema.md` (or vice-versa).
Append a one-line lint summary to `log/<YYYYMMDD>.md`.

---

## Templates

### `.obsidian-brain.json`

```json
{
  "name": "{Brain Name}",
  "sources": ["raw/"],
  "output": "wiki/",
  "link_style": "obsidian",
  "article_sections": [
    { "name": "Summary", "description": "Standalone briefing of the topic and why it matters", "required": true },
    { "name": "Key Ideas", "description": "Important claims, facts, mechanisms, or patterns" },
    { "name": "Connections", "description": "How this connects to other topics, people, projects, or workflows" },
    { "name": "Open Questions", "description": "Unresolved threads, gaps, things to revisit" },
    { "name": "Sources", "description": "Backlinks to all contributing raw files", "required": true }
  ]
}
```

`article_sections` is the main customization seam - edit it (and `schema.md`) to
reshape pages without touching this skill.

### `schema.md` (written into the vault by `init`)

```markdown
# Wiki Schema

Defines this brain's structure and conventions. Read before every compile;
co-evolved between you and the compiler. **You may edit this freely** - rename or
merge topics, add conventions, change the article structure. The compiler respects
your edits on the next run.

## Topics
{slug: one-line description}

## Entities
{slug: person / org / product this page tracks}

## Concepts
{slug: cross-cutting pattern - connects [topicA, topicB, topicC]}

## Article structure
{the section list from .obsidian-brain.json}

## Conventions
- Page types: topic (subject) / entity (person, org, product) / concept (cross-cutting pattern, auto-discovered)
- Filenames: lowercase-kebab slug OR Chinese (be consistent). Title/aliases hold the full name.
- Links: [[wikilink]] by basename; >= 2 outbound links per page.
- Dates: YYYY-MM-DD. Time-sensitive topics decay faster (6mo/18mo) than stable ones (24mo/48mo).
- Tags: free-form (no closed taxonomy). Add as useful.
- Split a page over ~200 lines.

## Evolution log
- {YYYY-MM-DD}: initial schema.
```

### Topic / entity page

```markdown
---
title: {Page Title}
type: topic            # topic | entity
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
sources: [raw/{source}.md]
coverage: medium       # high (5+ indep sources) | medium (2-4) | low (0-1)
# optional quality signals:
confidence: medium     # <= coverage; downgrade only
contested: true        # set when an unresolved contradiction remains
stale_after: 6m        # optional time-decay window for fast-moving pages
tags: []
---

# {Page Title}   {[as of YYYY-MM] if resting on aging sources}

## Summary
{standalone briefing; for time-sensitive topics, lead with the source date range}

## Key Ideas
...

## Connections
{[[other-page]] links - min 2}

## Open Questions
...

## Sources
- [[raw/{source}]]
```

### Concept page

```markdown
---
title: {Concept Name}
type: concept
created: {YYYY-MM-DD}
updated: {YYYY-MM-DD}
topics_connected: [{topicA}, {topicB}, {topicC}]
---

# {Concept Name}

## Pattern
{what recurs across 3+ topics, and why}

## Instances
- **{YYYY-MM}** in [[{topicA}]]: {what happened}
- **{YYYY-MM}** in [[{topicB}]]: {what happened}

## What This Means
{the "so what" - what this says about your work, decisions, or blind spots}

## Sources
- [[{topicA}]]
- [[{topicB}]]
```

### Captured source (`raw/<slug>.md`)

```markdown
---
source_url: {URL or "none"}
captured_at: {YYYY-MM-DD}
source_date: {YYYY-MM-DD or "undated"}
title: {Source Title}
context: {why this matters to you - the lens to read it through}
---

# {Source Title}

## Context
{your note on why this matters}

## Content
{the durable extracted text - article body, transcript excerpt, pasted notes}
```

---

## Notes

- **Companion skill**: for PDFs/DOCX/URLs/YouTube, convert with `/markitdown` first,
  then `capture` the resulting markdown. This skill stays lightweight by not
  re-implementing conversion or fetching.
- **No network fetch, no API keys, no scheduler** - by design. The whole loop is
  local file reads/writes the model performs.
- **Obsidian-native**: open `<vault>/` in Obsidian; `[[wikilinks]]`, the graph view,
  and search work out of the box. `INDEX.md` is your front door.
