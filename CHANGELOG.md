# CHANGELOG — `rasa.module.lexicon`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.0 — 2026-07-18

Initial ship — a **controlled subject vocabulary** (greenfield, author-requested).
The third slug-native sibling of `rasa.module.research` and `rasa.module.theory`;
the simplest module yet — no numeric id, no Python, no converters. Ships the `/term`
authoring driver at v0.1.0, because authoring *is* the ask for a lexicon.

### The capability

- **Define + distinguish subject terms.** One flat markdown file per *sense*,
  `lexicon/<slug>.md`, cited `[[slug]]`. Two load-bearing body sections:
  `## Definition` (genus + differentia, sourced inline) and `## Distinctions` (the
  payload — one `### vs [[neighbor]]` per confusable, axis-named prose).

### Design decisions locked (four-design / two-judge review)

- **Slug-native — the slug is the only identity** (filename == slug == `[[link]]`
  target); no minted id (unlike research's `RT-`/theory's `TH-`) because a term is
  always cited by name. INDEX orders alphabetically by slug; flat, not sharded.
- **The node is the SENSE** — polysemy splits into sense-qualified slugs
  (`monolith-geology`) + a disambiguation stub; rival definitions of one sense are
  `## Sense N` blocks; deprecation is `status: deprecated` + `## Superseded by`.
- **The distinction is a `[[wikilink]]` under `## Distinctions`**, axis-named prose;
  the section carries the contrast-type — **never** a typed `contrasts:`/`broader:`
  frontmatter edge. `related:` is the untyped Layer-3 slug mirror.
- **Sourced definitions, no judgment** — a definition cites the corpus registry
  (`[src-NNNN]`/`[lib-NNNNNN]`, a join key); the lexicon carries no `reliability` and
  mints no source id.
- **Authored, not ingested — no Python.** Spine + `/term` skill + template (theory's
  shape). The four health-checks ship as `/term lint` (report-only), not a
  `bin/check-shape`. `permissions` drops `shell:exec`.
- **module.catalog stays deferred and numeric-id-scoped** — lexicon is the slug-native
  family and removes extraction pressure; `requires.elements[]` stays empty.
- **The cadence clock over definitions** is the consuming domain's overlay, not the
  module's.

### Ships

- **Spine** — `content/lexicon-rules.md` → `.claude/lexicon-rules.md` (file-replace):
  the slug-native node, the definition/distinction model, senses/deprecation, the
  sourcing join, the boundaries, the four lint checks. Distinct filename (no collision
  with research/theory/atlas/library/proverbs rules).
- **Template** — `content/lexicon-template/term.md` → `.claude/lexicon-template/`
  (directory-mirror): the single-file per-term skeleton.
- **Skill** — `content/skills/term/SKILL.md` → `.claude/skills/` (directory-mirror):
  the `/term` driver (new/contrast/also/deprecate/list/lint), markdown-only, plus the
  inherited house skills `/sync`, `/promote`, `/whoami`.
- **Seam** — `seed/lexicon-canon.md.template` → `.claude/lexicon-canon.md`
  (skip-if-exists): the `field` facet + the shared tag taxonomy + an optional
  graduation target. `/term` warns (never blocks) on an undeclared field.
- **Index** — `seed/lexicon/INDEX.md.template` → `lexicon/INDEX.md` (skip-if-exists):
  the alphabetical-by-slug rollup.
- **Author docs** — `content/README.md` + `content/BUILD_PLAN.md` (opt-in).
- Canon-required files: Apache-2.0 LICENSE, `bin/init`, `bin/check-manifest`,
  SHA-stamped lockfile template, `.gitignore`.

### Notes

- Forked from the `rasa.module.theory` chassis (spine + skill + template, no code).
- Soft cross-references to `rasa.module.research` (a finding links `[[term]]`; `/xref`
  back-references distinctions), `rasa.module.atlas`/`theory` (a site/theory links a
  term), `rasa.module.library` (a definition cites `[lib-NNNNNN]`), and
  `rasa.domain.proverbs` (owns `src-NNNN` + reliability + the cadence clock). None
  hardened into `requires.elements[]`.
- `bin/check-manifest` GREEN; `bin/init` smoke-tested. Built locally; not yet pushed.
  Target repo: `RasaOS/module-lexicon`.
