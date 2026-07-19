# `rasa.module.lexicon` — content

What this module ships and where it installs. Author-time documentation (not
installed into consumer projects).

## The one-liner

The **lexicon** module: a slug-native controlled subject vocabulary whose payload is
precise, sourced **distinctions** between confusable terms — cited `[[term]]` by the
whole corpus. No numeric id, no Python.

## What installs where

| Source | Installs to | Policy | What it is |
|---|---|---|---|
| `content/lexicon-rules.md` | `.claude/lexicon-rules.md` | file-replace | The spine — the slug-native term node, the `## Definition` (genus+differentia, sourced) + `## Distinctions` (`### vs [[neighbor]]`, axis-named prose) model, senses/synonyms/deprecation, the sourcing join, the boundaries, the four `/term lint` checks. Distinct filename (no collision with research/theory/atlas/library/proverbs). |
| `content/lexicon-template/` | `.claude/lexicon-template/` | directory-mirror | The single-file per-term skeleton (`term.md`) `/term new` instantiates. |
| `content/skills/` | `.claude/skills/` | directory-mirror | The `/term` driver (markdown, no code) + the inherited house skills (`/sync`, `/promote`, `/whoami`). |
| `seed/lexicon-canon.md.template` | `.claude/lexicon-canon.md` | skip-if-exists | **The seam** — the `field` facet + the shared tag taxonomy + an optional graduation target. `/term` warns (never blocks) on an undeclared field. |
| `seed/lexicon/INDEX.md.template` | `lexicon/INDEX.md` | skip-if-exists | The alphabetical-by-slug rollup. Also creates the `lexicon/` root. |
| `seed/rasa.lock.json.template` | `.claude/rasa.lock.json` | init-only-with-sha | Connection-Contract lockfile, SHA-stamped at init. |
| `seed/rasa-deployment.md.template` | `.claude/rasa-deployment.md` | skip-if-exists | The deployment identity layer (SA-025); project-owned. |

## The capability

**Define + distinguish subject terms** — one light `lexicon/<slug>.md` per sense
(genus+differentia definition + axis-named distinctions), cited `[[slug]]` by the
corpus, sourced into the shared `src`/`lib` registry. Ships **zero terms**, **zero
Python**.

## The shape

Toolkit module, `requires.parent_kind: [domain, tenant]`, `requires.elements[]`
empty, `permissions` = `[fs:read, fs:write]` (no `shell:exec` — no code). The third
slug-native sibling of research/theory; **not** a numeric-id catalog. Soft cross-refs
to research (`/xref` back-references distinctions), atlas/theory (a site/theory links
a term), library (`[lib-NNNNNN]` sources), and the proverbs domain (owns `src-NNNN` +
the cadence clock).

## See also

- [`BUILD_PLAN.md`](BUILD_PLAN.md) — the full spec + design record.
- `content/lexicon-rules.md` — the installed spine.
- `../module-research/`, `../module-theory/` — the slug-native siblings.
- `../domain-proverbs/` — the reference consuming domain (the cadence overlay).
