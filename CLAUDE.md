# CLAUDE.md — `rasa.module.lexicon`

> **Who you are (SA-025).** `rasa.module.lexicon` — the RasaOS module for a controlled subject vocabulary: precise, sourced, distinction-first term definitions the whole corpus links by name. Substrate: **RasaOS**; role: **module**. On install `bin/init` renders this into `.claude/rasa-identity.md`; `/whoami` composes the full identity with the project's deployment layer.

Per-repo working contract for Claude sessions opened inside this folder. Extends
`~/.claude/CLAUDE.md` and the workspace `rasa.tenant.rasaos` tenant contract; does
not override them. (Referenced by identity, not filesystem path.)

## What you are when you're in this folder

You are working on **`rasa.module.lexicon`** — a `module`-kind Element: a slug-native
controlled vocabulary whose payload is precise distinctions between confusable terms.
The third slug-native sibling of `rasa.module.research` (topics) and
`rasa.module.theory` (theories) — **not** a numeric-id catalog like atlas/library.

You are working on **the module — the method + machinery — not a term corpus.** If
you find yourself defining a real term (megalith, obelisk), stop — that belongs in a
deployment's `lexicon/`, never in this Element. The one exception is an
obviously-placeholder example in a doc.

## The load-bearing ideas

**1. Slug-native, no numeric id.** A term's identity **is** its slug; cited
`[[megalith]]`. No `lex-NNNN` — unlike research's `RT-`/theory's `TH-`, a term needs
no stamp because you always cite it by name. Flat, not sharded.

**2. The distinction is the payload.** `## Distinctions` (`### vs [[neighbor]]`,
axis-named, sourced prose) is the reason the module exists. A definition you can find
anywhere; the distinction is the value.

**3. The distinction is prose, never a typed edge.** The `[[wikilink]]` is the graph
edge; the section carries that it's a *contrast*; the *how* is written out. **Never**
add a typed `contrasts:`/`broader:` frontmatter edge — it records only *that* two
terms are confusable, never *how*. `related:` is the untyped slug mirror.

**4. The node is the sense.** Polysemy splits into sense-qualified slugs
(`monolith-geology`) + a disambiguation stub; rival definitions of one sense are
`## Sense N` blocks; deprecation is `status: deprecated` + `## Superseded by`.

**5. Sourced definitions; the lexicon judges nothing.** A definition is genus +
differentia and cites the corpus registry (`[src-NNNN]`/`[lib-NNNNNN]`, a join key).
It carries **no `reliability`** (a `src` property) and mints no source id.

**6. Authored, not ingested — no Python.** A lexicon is written as you research; the
atlas/library converters have no analogue here. Spine + `/term` skill + template. The
four health-checks are `/term lint` (report-only), not a `bin/check-shape`.

**7. The corpus cites IN; a term never cites OUT to a record.** Sites/findings/theories
link `[[term]]`; a term does not point out to an atlas site as an example.

**8. The cadence clock is the domain's, not ours.** `rasa.domain.proverbs` adds the
longitudinal sweep over definitions. Don't build it here.

## Current status — v0.1.0 (ships the `/term` driver)

Ships the spine (`content/lexicon-rules.md`), the field seam
(`seed/lexicon-canon.md.template`), the per-term template
(`content/lexicon-template/term.md`), the seeded INDEX
(`seed/lexicon/INDEX.md.template`), the `/term` authoring skill, and the inherited
house skills. **No executable code.** `bin/check-manifest` GREEN.

## Source of truth

- **Canon** (`rasa.tenant.rasaos` workspace `canon/`) — authoritative. Spec §6
  defines the `module` kind; ELEMENT_CONTRACT.md §7 the install policies.
- **`content/lexicon-rules.md`** — the installed spine (the discipline).
- **`content/BUILD_PLAN.md`** — the spec + the slug-native/no-Python decisions + the
  version plan.
- **`rasa.json`** — the formal declaration + install manifest.

## Don'ts

- **You are NOT the template, NOT `module.research`/`theory`/`atlas`/`library`.** If
  this contract ever describes another Element, that's template-CLAUDE.md drift — flag it.
- **Don't mint a numeric id; don't shard by first letter; don't add a typed relation
  edge** (distinctions are prose; `related:` is the untyped mirror).
- **Don't write an unsourced definition; don't put `reliability` on a term; don't add
  a `## Examples` section pointing out to sites.**
- **Don't add executable code / a bulk importer / a cadence clock here.**
- **Don't hard-stop authoring.** `/term` warns; the only hard-stop is graduation.
- **Don't bump `contract_version`.** Stays `1.3.0`; migration is a coordinated
  `bin/lock-sequence`, never a per-element bump.
- **Don't `bin/init` this Element into itself.** `content/` is the source.
- **Don't push from the Cowork sandbox.** Local commit + tag only; the author pushes.

## How a version bump works

- **Patch** — wording/template fix. **Minor (→0.2.0)** — a new `/term` op, a new
  optional body section, seam hardening after a first consumer. **Major (→1.0.0)** —
  node shape + slug-native model + the distinction contract locked after two real
  verticals.

Each bump: edit `VERSION` + `rasa.json#version`, write a CHANGELOG entry, run
`bin/check-manifest`, commit + tag `v<version>`. Update the workspace
`elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2) + a line in
`canon/AUDIT.md`.
