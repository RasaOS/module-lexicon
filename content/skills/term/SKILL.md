---
name: term
description: Author and maintain a controlled subject vocabulary — define terms and, above all, distinguish the confusable ones (megalith vs monolith, obelisk vs stele). Slug-native markdown terms cited [[slug]]; no code, no bulk import. Reads .claude/lexicon-rules.md (the discipline) + .claude/lexicon-canon.md (the field facet). Triggered by "/term", "define a term", "what's the difference between", "distinguish", "add to the glossary", "lexicon", "vocabulary term", "monolith vs megalith".
---

# /term — the lexicon authoring driver

Author `lexicon/<slug>.md` — a slug-native controlled vocabulary whose payload is
precise, sourced **distinctions** between confusable terms. **Read
`.claude/lexicon-rules.md` first** (the node, the definition/distinction sections,
senses, the sourcing join). The `field` facet is the project-owned
`.claude/lexicon-canon.md` seam.

Markdown only — **no executable code, no bulk import.** A lexicon is authored as you
research. All operations **stage** files; the human commits.

## Behavior contract

- A term's identity **is** its slug (`lexicon/<slug>.md`, cited `[[slug]]`) — no
  numeric id. Renaming is breaking; leave a `Renamed → [[new-slug]]` stub.
- The node is a **sense**: split polysemy into sense-qualified slugs
  (`monolith-geology`) + a disambiguation stub; rival definitions of one sense go in
  `## Sense N` blocks.
- A **definition** is genus + differentia, sourced `[src-NNNN]`/`[lib-NNNNNN]`.
- A **distinction** is a `### vs [[neighbor]]` in `## Distinctions`, **axis named**,
  sourced prose — **never** a typed `contrasts:` frontmatter edge. Mirror the slug
  into `related:`; add the reciprocal on the neighbour.
- The corpus cites **in** to a term; a term never cites **out** to an atlas
  site/library doc as an example.
- **Warn, never block.** No hard-stop mid-authoring; the only hard-stop is
  graduation (the seam's `promotion_target`).

## Process

Operate on `lexicon/` (default; the `lexicon_root` in the seam) and read the seam
for the declared `field` values:

- **`/term new "<Term>" [field]`** — scaffold `lexicon/<slug>.md` from
  `.claude/lexicon-template/term.md`: set `term`/`slug`, write a **genus+differentia
  sourced** `## Definition`, add the INDEX row. **Warn** (don't block) if `field` is
  undeclared in the seam. If the word is already a different sense, create a
  sense-qualified slug + a disambiguation stub.
- **`/term contrast <slug> <neighbor-slug>`** — the payload flow: **name the axis**,
  write the sourced differentia into `<slug>`'s `## Distinctions` as
  `### vs [[neighbor-slug]]`, mirror the slug into `related:`, and **offer the
  reciprocal** distinction on the neighbour.
- **`/term also <slug> "<synonym>"`** — record a synonym under `## Also called`
  (with register/era); promote it to its own node only if it needs distinctions.
- **`/term deprecate <slug> <current-slug>`** — set `status: deprecated`, add
  `## Superseded by [[current-slug]]`; never delete.
- **`/term list [field]`** — the roster (alphabetical by slug), optionally by field.
- **`/term lint`** — the four health-checks (report, never auto-fix): (1) a slug that
  collides with a topic/theory name → **error**; (2) a one-sided distinction (A→B
  without B→A) → finding; (3) a bare-word slug beside ≥2 senses that isn't a
  disambiguation stub → finding; (4) an unsourced `## Definition` → warn.

Inherited house skills `/sync`, `/promote`, `/whoami` ship unchanged.

## What NOT to do

- Don't mint a numeric id; don't shard by first letter; don't rename a slug casually.
- Don't add a typed `contrasts:`/`broader:` frontmatter edge — distinctions are
  prose under `## Distinctions`, related-slugs go in the untyped `related:`.
- Don't write an unsourced definition; don't put `reliability` on a term (it's a
  `src` property).
- Don't add a `## Examples` section pointing out to atlas sites.
- Don't build a cadence clock, a bulk importer, or any executable code here.
- Don't `bin/init` this Element into itself; don't push from the sandbox.

## Done when

- New/edited terms are valid `lexicon/<slug>.md` files, staged not committed; the
  INDEX row is added/updated; distinctions are reciprocal and sourced.
- `/term lint` reports no errors (findings/warnings reviewed).
- The human reviews and commits.
