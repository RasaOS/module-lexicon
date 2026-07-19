# Lexicon Rules

The portable controlled-vocabulary discipline that `rasa.module.lexicon` installs
at `.claude/lexicon-rules.md`. It covers the one thing the module exists to do —
**define subject terms and, above all, distinguish the confusable ones** (megalith
vs monolith, obelisk vs stele, erratic vs glacial-boulder). **Read this file when
adding a term, writing a definition, drawing a distinction, or deprecating a
term.**

This file is **Element-owned** — it refreshes on upgrade. It deliberately does
**not** decide the one thing that varies per project:

- **The `field` facet** (which subject fields — archaeology, geology, … — group the
  terms).

That lives in the project-owned **`.claude/lexicon-canon.md`** seam. This file
references it; it hardcodes none of it. `/term` **warns** (never blocks) on an
undeclared field — a lexicon never hard-stops the researcher mid-authoring.

---

## The one idea, first: a term is its name, and its value is the distinction

A term is **slug-native**: its identity *is* its slug, the filename *is* its slug,
and it is cited **`[[megalith]]`** — never a minted id. It is the third slug-native
sibling of `rasa.module.research` (topics) and `rasa.module.theory` (theories),
**not** a numeric-id catalog like atlas/library.

And a glossary's value is not the definition — a definition you can find anywhere —
it is the **distinction**: what megalith *is*, and exactly how it differs from
monolith, from obelisk, from menhir. `## Distinctions` is the payload; everything
else supports it.

---

## The model in one screen

```
   THE TERM NODE (slug-native, one file per SENSE)     HOW IT COMPOSES
   ───────────────────────────────────────────────    ───────────────────────────────
   lexicon/                                            a site/finding/theory links [[megalith]]
     INDEX.md          alphabetical rollup by slug     a definition cites [src-0107] / [lib-000318]
     megalith.md       filename == slug == [[link]]      (the corpus-wide registry — join key only)
       ## Definition   genus + differentia, sourced    /xref (research's) back-references every [[link]]
       ## Distinctions ### vs [[neighbor]], axis-named
     monolith-geology.md · monolith-architecture.md    id = the slug. no lex-NNNN. flat, not sharded.
     monolith.md       (disambiguation stub)
```

---

## What a term is — and is not

A term is a **sense**, identified by a **slug**, cited by **name**. Three boundaries
keep it in its lane:

- **A term is not a research topic.** A `module.research` topic is a *sustained
  investigation* (a folder with a log, findings, open questions); a term is a
  *settled definition + its distinctions* (one file). *Discriminator: are you
  figuring something out → topic; are you saying what a word means and how it
  differs → term.* A term whose meaning is genuinely under investigation is a topic
  until it settles.
- **A term is not the method vocabulary.** `rasa.domain.proverbs` ships a
  subject-agnostic *method* vocabulary (`topic`, `State of play`, `cadence`). This
  module holds *subject* terms (megalith, obelisk). Subject terms are **deployment
  content** — they live in a deployment's `lexicon/`, never in this Element, exactly
  as `research/<topic>/` folders do. **The Element ships zero terms.**
- **A term is cited, never citing out to a record.** The corpus points *in* to a
  term (`[[megalith]]`); a term does **not** point out to an atlas site or a library
  document as an "example" (that would invert the one-way flow and blur the
  slug-term vs numeric-record line). Illustrative instances, if wanted, are plain
  prose in `## Scope`.

## The term node

One term is **one flat file per sense**: `lexicon/<slug>.md`. The filename is the
slug; the slug is the id; the slug is the `[[link]]` target. **No numeric id** —
unlike research's `RT-` or theory's `TH-`, a term needs no stamp because you always
cite it by name.

**Flat, not sharded.** Slugs have no numeric axis to bucket on, and a glossary's
whole affordance is *browse-by-name*; first-letter foldering would push
classification into the filesystem and move a file on a rename. (Frozen escape hatch
if a deployment ever outgrows a flat directory: a stable **hash-prefix bucket on the
slug** — never the first letter, never a mutable field.)

**The node is the *sense*, not the *word*.** Renaming a slug is a breaking change
(fix the back-references, or leave a `Renamed → [[new-slug]]` redirect stub). Pick
the slug carefully once.

### Frontmatter — scalar and machine-checkable only; no relation edges

```yaml
---
term: Megalith                 # [M] prefLabel / display form; the H1 mirrors it
slug: megalith                 # [M] id == filename == [[link]] target
sense:                         # [M] OMIT unless polysemous; matches the slug qualifier
status: active                 # [M] draft | active | provisional | deprecated
field: archaeology             # [D-facet] project-owned; grouped in INDEX; /term warns if undeclared
tags: [megalithic, stone]      # [M] flat; from the ONE taxonomy shared across research/theory/lexicon
related: [monolith, obelisk, menhir]   # [M] UNTYPED Layer-3 slug mirror of the prose [[links]]; /xref reconciles
sources: [src-0107, lib-000318]        # [M] join keys into the corpus-wide registry (a scalar list)
created: 2026-07-18
updated: 2026-07-18
# --- added by rasa.domain.proverbs; INERT without it ---
# cadence: 180d
# last_swept: 2026-07-18
---
```

*Legend:* **`[M]`** = a module-owned key (its meaning is fixed by this spine);
**`[D-facet]`** = a project-owned facet (the deployment defines its values). `[M]`
marks *who owns the key*, not that a value is required — `sense:` is omitted unless
polysemous, and `tags`/`related`/`sources` are legitimately empty on a `draft` term.

`related:` is the fleet-native **untyped** Layer-3 matcher that `/xref` reconciles
against the prose `[[links]]`. It is **never** a typed `contrasts:` / `broader:`
edge — the contrast *type* and *axis* live in prose only (see below).

### Body sections

Two are load-bearing; the rest are as-needed:

| Section | Required? | Job |
|---|---|---|
| **`## Definition`** | **Yes** | one preferred meaning, **genus + differentia**, sourced inline `[src-NNNN]` / `[lib-NNNNNN]` |
| **`## Distinctions`** | **Yes — the payload** | one `### vs [[neighbor]]` per confusable; **name the axis**; sourced prose differentia |
| `## Scope` | recommended | include/exclude boundaries; illustrative instances as plain prose |
| `## Sits within` | recommended | genus/species via `[[wikilinks]]` in prose (broader/narrower) — never a frontmatter tree |
| `## Also called` | as needed | synonyms, with register/era per line |
| `## Sources` | if anything is sourced | resolves the join keys; **never** records `reliability` (a `src` property) |
| `## Sense N` | when rival definitions of ONE sense coexist | competing sourced framings, held side by side |
| `## Superseded by [[…]]` | when `status: deprecated` | points to the current term |
| `## History` | optional | etymology, coinage, deprecation trail |

## `## Definition` — genus + differentia, sourced

State the **genus** (the kind of thing it is) and the **differentia** (what
distinguishes it within that kind), then cite the authority inline. A definition
without a source is a draft; the `/term lint` check flags it. Keep it to one
preferred meaning — rival framings of the *same* sense go in `## Sense N`; a
*different* meaning of the same word is a *different node* (see Senses).

## `## Distinctions` — the payload

The reason the module exists. For each confusable near-neighbour, a subsection:

```markdown
### vs [[monolith]]
**Axis: cardinality.** A *monolith* is **one** stone; a *megalith* is any large
structural stone, including multi-stone works … [src-0107] [src-0042]
```

Three rules:

1. **The `[[wikilink]]` is the graph edge.** It is already resolved and
   back-referenced by research's `/xref`; you author no separate edge.
2. **The section carries the type.** That this link is a *contrast* (not a synonym
   or a parent) is carried by its living under `## Distinctions` — not by a typed
   frontmatter field. A typed `contrasts:` array would record only *that* two terms
   are confusable, never *how*; it is strictly less informative than one differentia
   sentence and is the `skos:related` mistake wearing a better label. **Never add
   one.**
3. **Name the axis, then write the differentia.** Open each subsection by naming the
   dimension of difference (cardinality, degree-of-working, provenance, shape,
   scale), then the sourced prose. Mirror the neighbour's slug into `related:`, and
   offer the reciprocal distinction on the neighbour (`/term contrast` does this;
   `/term lint` flags a one-sided distinction).

## Senses, synonyms, deprecation

- **Polysemy → one node per sense.** One word with two meanings splits into
  sense-qualified slugs (`monolith-geology`, `monolith-architecture`), plus a bare
  `monolith.md` **disambiguation stub** (two lines pointing at the senses) that
  exists **only once ≥2 senses do**. Each sense is a clean `[[link]]` target.
- **Rival definitions of ONE sense → `## Sense N` blocks** in the same node
  (competing authorities on the same concept's boundary, held side by side). This is
  *not* polysemy and does not split the node.
- **Synonyms → `## Also called`,** with register/era. If a synonym deserves its own
  distinctions, promote it to its own node and cross-link.
- **Deprecation → `status: deprecated` + `## Superseded by [[…]]`.** The term is
  kept (never deleted); the pointer names the current term.

## Sourcing — a join key, never a judgment

A definition cites the corpus-wide registry by **scalar join key**: `[src-NNNN]`
(the proverbs domain's evidence registry) or `[lib-NNNNNN]` (a `rasa.module.library`
document). The lexicon **mints no source id** and carries **no `reliability`** — a
source's reliability is a `src` property, resolved *there*. Drop the domain/library
and a `[src-…]` reference degrades to an opaque token; the definition still reads.

## `/term lint` — the four health-checks (report, never auto-fix)

`/term lint` walks the deployment's `lexicon/` and reports:

1. **Namespace collision** — a `lexicon/<slug>` whose slug also names a
   `research/<topic>` or a theory → **error** (one slug, one meaning across the
   corpus).
2. **One-sided distinction** — A has `### vs [[B]]` but B has no reciprocal → finding.
3. **Missing sense-stub** — a bare-word slug alongside ≥2 qualified senses that is
   not a disambiguation stub → finding.
4. **Unsourced definition** — a `## Definition` with no `[src]`/`[lib]` → warn.

These are the module's discipline made checkable; they never block authoring.

## What a consuming domain adds — NOT here

`rasa.domain.proverbs` layers longitudinal discipline over the lexicon,
**additively**: a **cadence clock** (`cadence:` + `last_swept:`) so a contested
definition's *currency* becomes a dated, sweepable question (a sweep advances
`last_swept` and logs a line even when nothing changed), and the project's
tag/field taxonomy. The domain holds the **clock**; the term node holds the
**plurality**. Do not build the clock here.

## Conventions (mandatory)

- **The slug is identity.** `lexicon/<slug>.md`, cited `[[slug]]`. No numeric id.
  Renaming is breaking — fix back-references or leave a redirect stub.
- **The node is the sense.** Polysemy splits into sense-qualified nodes; a bare word
  with ≥2 senses is a disambiguation stub.
- **The distinction is prose under `## Distinctions`.** The `[[wikilink]]` is the
  edge; the axis + differentia are written out; **never** a typed frontmatter edge.
- **Every definition is genus + differentia and sourced.** Unsourced → a draft.
- **Cite the registry, judge nothing.** `[src]`/`[lib]` are join keys; reliability
  lives on `src`, not here.
- **The corpus cites IN to a term; a term does not cite OUT to a record.**
- **Never delete a term — deprecate it** (`status: deprecated` + `Superseded by`).
- **Author freely; `/term` warns, never blocks.** The hard-stop is graduation, not
  authoring.

## Soft cross-references to sibling modules (degrade gracefully)

Present-if-mounted; never hardened into `requires.elements[]`:

- **`rasa.module.research`** — a finding links `[[term]]`; research's `/xref`
  traverses `lexicon/` and back-references every distinction edge for free.
- **`rasa.module.atlas`** — a site is described with `[[term]]` in its body/tags.
- **`rasa.module.theory`** — a theory's statement uses `[[term]]`.
- **`rasa.module.library`** — a definition cites a `[lib-NNNNNN]` document.
- **`rasa.domain.proverbs`** — owns `src-NNNN` + reliability + the cadence clock.
- A future **`module.catalog`** is *numeric-id-scoped only* and does not include this
  slug-native module; `requires.elements[]` stays empty.
