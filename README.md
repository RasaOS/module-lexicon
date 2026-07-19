# Rasa · Module · Lexicon

**Canonical name:** `rasa.module.lexicon`
**Repo / folder:** `module-lexicon`
**Kind:** `module` (canon Spec §6)
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (spine + seam + template + the `/term` authoring skill — no code)
**Status:** Built locally; not yet pushed. Target: `RasaOS/module-lexicon`.

## What this is

A portable **controlled subject vocabulary**, mountable into any domain or
orchestrator. A slug-native glossary whose whole value is precise, sourced
**distinctions** between confusable terms — megalith vs monolith, obelisk vs stele,
erratic vs glacial-boulder. The third slug-native sibling of
[`rasa.module.research`](../module-research/) and [`rasa.module.theory`](../module-theory/)
— **not** a numeric-id catalog like atlas/library.

Its one idea: a term's identity **is** its slug, cited `[[megalith]]`; and a
glossary's value isn't the definition (findable anywhere) but the **distinction** —
what a thing *is* and exactly how it differs from its near-neighbours.

## The term node

One flat markdown file per *sense*, named by its slug:

```
lexicon/
  INDEX.md                    # alphabetical-by-slug rollup (not a dashboard)
  megalith.md                 # filename == slug == [[link]] target
  monolith-geology.md         # sense-qualified when polysemous
  monolith-architecture.md
  monolith.md                 # 2-line disambiguation stub (only once ≥2 senses exist)
```

Two body sections are load-bearing: **`## Definition`** (genus + differentia,
sourced inline `[src-NNNN]`) and **`## Distinctions`** — the payload: one
`### vs [[neighbor]]` per confusable, each **naming its axis** with a sourced prose
differentia.

## The distinction model

The `[[wikilink]]` under `## Distinctions` **is** the graph edge (research's `/xref`
back-references it); that it's a *contrast* is carried by the section; the *how* is
prose. **No typed `contrasts:` frontmatter edge** — that records only *that* two
terms are confusable, never *how*. `related:` is the fleet-native untyped slug
mirror.

## Slug-native — no numeric id, no Python

- **No minted id** — unlike research's `RT-` / theory's `TH-`, a term needs no stamp
  because you always cite it by name. INDEX orders alphabetically by slug; flat, not
  sharded.
- **No code** — the atlas/library Python existed only for lossless bulk conversion; a
  lexicon is **authored as you research**, not ingested. So: spine + `/term` skill +
  template, no converters, no round-trip test.

## The `/term` skill

| Op | Does |
|---|---|
| `new` | scaffold a term (slug, sourced genus+differentia definition) |
| `contrast` | the payload: name the axis, write the sourced differentia, mirror `related:`, offer the reciprocal |
| `also` / `deprecate` | synonyms; deprecate (never delete) → `## Superseded by` |
| `list` / `lint` | roster; the four health-checks (report, never auto-fix) |

Plus the inherited house skills `/sync`, `/promote`, `/whoami`.

## Boundaries

- **Not a research topic** — a term is a settled definition, not an investigation.
- **Not the method vocabulary** — subject terms (megalith) are deployment content;
  the proverbs `vocabulary.md` is subject-agnostic method terms.
- **Cited in, never citing out** — the corpus links `[[megalith]]`; a term never
  points out to an atlas site as an example.

## Composition

A site/finding/theory links `[[term]]`; a definition cites a `[src-NNNN]`/`[lib-NNNNNN]`
(a join key — the lexicon carries no reliability, mints no source id). Drop lexicon →
every `[[megalith]]` degrades to a quiet dangling link ("the next term to author").

## Install

`bin/init [target-dir]` reads `rasa.json` and applies each `element.files[]` /
`seed.files[]` entry by policy. Installs the spine + template + `/term` skill into
`.claude/`, seeds the field seam + INDEX + lockfile.

## See also

- `content/lexicon-rules.md` — the installed spine.
- `content/BUILD_PLAN.md` — the full spec + design record.
- `../module-research/`, `../module-theory/` — the slug-native siblings.
- `../domain-proverbs/` — owns `src-NNNN` + reliability + the cadence clock over terms.
