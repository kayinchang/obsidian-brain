# obsidian-brain

A lightweight, **single-machine** Karpathy-style *"compile, don't retrieve"* second
brain for Obsidian, packaged as a [Claude Code](https://claude.com/claude-code) skill.

Capture raw sources into an immutable `raw/` folder, then **compile** them into
interlinked wiki pages (topics / entities / concepts) with per-page **coverage** and
**time-decay** so old claims never silently harden into fact. No approval gate, no
cloud, no API keys — you drive it.

## Install (adopt into a project)

This is a **project-scoped** skill: install it into the project that holds your vault.
It is manual-only and never auto-triggers.

```bash
mkdir -p <vault-project>/.claude/skills/obsidian-brain
curl -L https://raw.githubusercontent.com/kayinchang/obsidian-brain/main/SKILL.md \
  -o <vault-project>/.claude/skills/obsidian-brain/SKILL.md
```

Then open Claude Code in `<vault-project>` and run `/obsidian-brain init`. The vault
data (`raw/`, `wiki/`, `schema.md`, `.obsidian-brain.json`, `log/`) lives at the
project root — open that same folder in Obsidian.

## The loop

```text
/obsidian-brain init       # scaffold the vault (config + schema.md + folders)
/obsidian-brain capture    # save a source into raw/  (for PDFs/URLs, convert with markitdown first)
/obsidian-brain compile    # compile raw/ into the wiki (topics / entities / concepts)
/obsidian-brain query ...  # answer from the compiled wiki, grounded (no hallucination)
/obsidian-brain lint       # stale / orphan / low-coverage / contested / time-decay checks
```

## Why it stays sane as it grows

A second brain only gets bigger. The anti-fragility lives in the prompt as a fixed
cost, not as per-page ceremony:

- **Per-page `coverage`** (objective, from independent source count) — tells a reader
  when to trust the page vs. fall back to `raw/`.
- **Time-decay** — every claim is calibrated against its source date; aging claims get
  `[as of YYYY-MM]`, stale ones `⚠️`, conflicts prefer the newer source.
- **Concept auto-discovery** — patterns spanning 3+ topics become interpretive
  `concepts/` pages, so the brain self-organizes.
- **Per-day logs** + a keyword-aliased `INDEX.md` — the catalog and history never
  collapse into one giant file.

Customize it by editing the vault's `schema.md` and the `article_sections[]` array in
`.obsidian-brain.json` — not the skill.

## Lineage / credits

- **Base** — compile algorithm forked from
  [ussumant/llm-wiki-compiler](https://github.com/ussumant/llm-wiki-compiler) (MIT):
  scan → classify + date → compile topics → concept auto-discovery → INDEX → log,
  plus per-section coverage tags, time-decay, and the `article_sections[]` config seam.
- **Grafts** — per-day log files (idea from
  [lewislulu/llm-wiki-skill](https://github.com/lewislulu/llm-wiki-skill)); `contested`
  flag, paragraph-level provenance (`^[raw/...]`), basename `[[wikilinks]]`, and the
  ~200-line page-split rule from the author's own larger Obsidian system.
- **Trimmed** to stay single-machine and light — free tags, three page types, non-ASCII
  filenames allowed, no gate / cloud / scheduler; file & URL conversion delegated to a
  companion markitdown skill.

## License

MIT — see [LICENSE](LICENSE).
