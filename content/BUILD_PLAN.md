# `rasa.module.lexicon` — Specification & Design Record

**Status:** v0.1.0 = the spine + seam + template + the `/term` authoring skill. No
executable code, no round-trip fixture. Author-time design record behind the
installed spine (`content/lexicon-rules.md`).

---

## Why this module exists

Requested directly by the workspace author (2026-07-18): a deep, controlled
vocabulary so the research program always knows exactly what a thing is called and
how it differs from its near-neighbours (monolith vs megalith, obelisk vs stele,
erratic vs glacial-boulder). Every site (`module.atlas`), finding (`module.research`),
and theory (`module.theory`) draws on it by linking `[[term]]`.

## The family verdict — slug-native, not a catalog

The fleet has two node families: **numeric-id catalogs** (atlas `site-NNNNNN`,
library `lib-NNNNNN` — many opaque records cited by minted id, bulk-ingested) and
**slug-native named nodes** (research topic-slug, theory theory-slug — a named thing
cited by `[[slug]]`, authored). A term (megalith) is cited by its **name**, so it is
slug-native — the **third sibling of research/theory**, occupying the empty cell of
the 2×2: identity from the name, one light file per record.

**No minted id at all.** Unlike research (`RT-`) and theory (`TH-`), which keep an
internal stamp, a term drops even that — you always cite it by name, and an id the
corpus never cites is dead weight. INDEX orders alphabetically by slug; **flat, not
sharded** (a glossary's affordance is browse-by-name; first-letter foldering would
move a file on rename). Frozen escape hatch if a deployment outgrows flat: a
hash-prefix bucket on the slug, never the first letter.

## Why no Python

The atlas/library Python exists solely for lossless bulk conversion of thousands of
external rows (KML, a Drive export). A lexicon has **no external corpus to ingest** —
it is authored as you research. So the converter/round-trip-fixture justification
never fires. The module is **theory-shaped**: spine + `/term` skill + template. The
four term-health-checks ship as the **`/term lint`** operation (report-only), not a
`bin/check-shape` — the shipped *content* carries no Python (no converters, no
round-trip fixture); the only Python is the fleet-standard `bin/check-manifest`
primitive, byte-identical to every module.
`permissions` drops `shell:exec` accordingly.

## The term node

One flat file per **sense**: `lexicon/<slug>.md`. The node is the *sense*, not the
*word* — polysemy splits into sense-qualified slugs (`monolith-geology`,
`monolith-architecture`) + a disambiguation stub once ≥2 senses exist. Frontmatter is
scalar-only (`term`, `slug`, `sense?`, `status`, `field`, `tags`, `related`,
`sources`, dates) — **no relation edges**. Two body sections are load-bearing:
`## Definition` (genus + differentia, sourced) and `## Distinctions` (the payload).

## The distinction model (the crux)

The edge is first-class; the type and payload are prose. A distinction to
`[[obelisk]]` is a `[[wikilink]]` in the `## Distinctions` section — the wikilink *is*
the graph edge (research's `/xref` back-references it). That the edge is a *contrast*
is carried by the **section**; the differentia is written out with the **axis named
first** (cardinality, degree-of-working, provenance…). **No typed `contrasts:`
frontmatter edge** — it records only *that* two terms are confusable, never *how*, is
strictly less informative than one differentia sentence, and is the `skos:related`
mistake wearing a better label. `related:` is the untyped Layer-3 slug mirror `/xref`
reconciles.

Rejected: a `## Examples` section pointing out to atlas sites — it inverts the
one-way-in flow (the corpus cites *in* to a term) and blurs the numeric-record vs
slug-term line. Instances, if wanted, are plain prose in `## Scope`.

## Senses, synonyms, deprecation

Node = sense (sense-qualified slugs + disambiguation stub); rival definitions of one
sense = `## Sense N` blocks; synonyms = `## Also called`; deprecation = `status:
deprecated` + `## Superseded by [[…]]` (kept, never deleted).

## Sourcing

A definition cites the corpus-wide registry by scalar join key (`[src-NNNN]` /
`[lib-NNNNNN]`). The lexicon **mints no source id** and carries **no `reliability`** —
reliability is a `src` property (the proverbs domain's), resolved there.

## Boundaries

- **Term vs research topic** — a definition vs a sustained investigation.
- **Subject lexicon vs the proverbs method vocabulary** — subject terms are
  deployment content; the method vocabulary is the domain's Element.
- **Cited in, not out** — the corpus links `[[term]]`; a term never points out to a
  record.

## Skills

- **v0.1.0** — `/term` (new / contrast / also / deprecate / list / lint) + the
  inherited house skills.
- **v0.2.0 (behind the gate)** — richer `/term lint`, optional additional body
  sections, seam hardening after a first real vertical. Any `module.catalog` edge
  waits on a kernel dependency-resolver (and is numeric-id-scoped — it does not
  include this slug-native module).

## Version plan

- **v0.1.0 (this)** — spine + seam + template + `/term`. `bin/check-manifest` GREEN;
  `bin/init` smoke-tested. Local commit + tag; push is the author's.
- **v0.2.0** — lint polish, section additions, seam hardening after the first real
  lexicon is authored.
- **v1.0.0** — the slug-native node + the distinction contract locked after two real
  verticals.

## How `domain.proverbs` composes it

The domain adds `rasa.module.lexicon` to `requires.elements[]` (a minor additive
bump) and layers a **cadence clock** (`cadence:` + `last_swept:`) so a contested
definition's currency becomes a dated, sweepable question. The domain holds the
clock; the term node holds the plurality. Terms are authored in the **deployment**
(`lexicon/<slug>.md`), never the Element — which ships zero terms.

## First consumer

- **`rasa.domain.proverbs`** — the reference consumer; requires this module and
  sweeps its definitions longitudinally.
