---
term: {{TERM}}
slug: {{SLUG}}
sense:                         # omit unless polysemous; matches the slug qualifier
status: draft                  # draft | active | provisional | deprecated
field:                         # project-owned facet (see .claude/lexicon-canon.md); /term warns if undeclared
tags: []                       # flat; from the shared taxonomy
related: []                    # untyped slug mirror of the [[links]] in the prose below
sources: []                    # join keys into the corpus registry: src-NNNN / lib-NNNNNN
created: {{TODAY}}
updated: {{TODAY}}
# --- added by rasa.domain.proverbs; inert without it ---
# cadence: 180d
# last_swept: {{TODAY}}
---

# {{TERM}}

## Definition
<!-- One preferred meaning: GENUS (the kind of thing it is) + DIFFERENTIA (what sets
     it apart within that kind), sourced inline [src-NNNN] / [lib-NNNNNN]. An
     unsourced definition is a draft (/term lint flags it). -->

## Distinctions
<!-- THE PAYLOAD. One subsection per confusable near-neighbour:

### vs [[neighbor-slug]]
**Axis: <cardinality | degree-of-working | provenance | shape | scale | …>.**
<the sourced prose differentia — how THIS term differs from that one> [src-NNNN]

Mirror each neighbour's slug into `related:` above, and add the reciprocal
distinction on the neighbour (/term contrast does both). -->

## Scope
<!-- Include/exclude boundaries. Illustrative instances go here as plain prose —
     never an outbound [[link]] to an atlas site (the corpus cites IN to a term). -->

## Sits within
<!-- Genus/species in prose: a kind of [[broader-term]]; specialises into
     [[narrower-term]]. Not a frontmatter tree. -->

## Sources
<!-- Resolves the `sources:` join keys. Reliability is a `src` property (recorded on
     the src record, in the proverbs domain) — NEVER on a term.
- [src-NNNN] — <author/title>. -->
