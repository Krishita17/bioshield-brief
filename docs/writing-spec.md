# BioShield Brief — Writing Spec

The reproducible spec behind this repo: what the piece is, how it's structured, the quality bar, and the sourcing rules. Anyone (starting with the author) can use this to update the brief as the field moves.

**Author / sole maintainer:** Krishita Sanjay Choksi

## 1. Purpose

A short, rigorously-sourced explainer that maps the dual-use risks of AI in biosecurity and the governance gaps, written from a security-engineer's perspective. It is a defensive, governance-oriented artifact for a policy / fellowship audience — a credibility bridge from an AI + medical-device-security background into biotech/biosecurity policy.

**One-line pitch:** maps the dual-use risks of AI in biosecurity and the governance gaps, from a security-engineer's lens — credibility in biotech policy without leaving the AI/security lane.

## 2. Audience

Fellowship reviewers and policy readers at the AI–biotech intersection. They spot bluffing instantly; rigor and evenhandedness read as maturity.

## 3. Structure (target ~2,000–2,500 words)

1. **Framing / hook** — why AI-in-biosecurity is a *now*-problem; the dual-use tension in one crisp paragraph.
2. **Capability landscape** — biological design tools, LLMs, lab automation. Each as **capability → benefit → concern**. Never as method.
3. **The dual-use core** — inseparability, diffusion, pace mismatch (Collingridge); why security thinking (living with irreducible tradeoffs) helps.
4. **Governance gaps** (analytical center) — the oversight *stack with seams*: model developers → design-tool providers → synthesis screening → research/publication → international. Gap-by-gap.
5. **Security-engineer's lens** (differentiator) — the translation table; re-describe the gaps as security anti-patterns.
6. **Toward better governance** — range of options with tensions, not a decree.
7. **Responsible-scope note** — explicit non-operational, defensive statement.

## 4. Figures (all original, conceptual, non-operational)

- `figures/dual-use-tension.mmd` — one capability branching to benefit + concern, governance mediating.
- `figures/governance-gap-map.mmd` — the five-layer stack with seams highlighted.
- `figures/security-translation-table.md` — the signature security ↔ biosecurity table.
- `figures/pace-mismatch.svg` — capability curve rising faster than governance response.

## 5. Quality bar

- **Rigor over length.** Every non-obvious claim sourced; no hand-waving.
- **Evenhandedness.** Present safety-vs-openness and innovation-vs-control fairly; where experts disagree, say so.
- **The security lens, explicitly.** It's the whole differentiator — lean into it in the table and Section 5.
- **Responsible non-operationality.** Conceptual throughout; zero method; state that intentionally.
- **Clean, original visuals.**

## 6. Sourcing rules

- Prefer primary/official sources over aggregators.
- **Date every claim** — this field moves fast (executive orders, framework revisions, and lab policies changed within months in 2024–2025).
- Represent contested points evenhandedly.
- Because it's a live topic, refresh citations before any major reuse rather than writing from memory.

### Search starting points
AI and biosecurity dual-use · biological design tools governance · DNA synthesis screening · dual-use research of concern (DURC/PEPP) oversight · AI safety institute biological risk evaluations · Biological Weapons Convention and emerging technology · AI model biological-capability evaluations.

## 7. Definition of done

- [x] Explainer (Markdown, ~2,000–2,500 words, fully cited)
- [x] 3–4 original conceptual figures/tables
- [x] Dated references section
- [x] One-page executive summary
- [x] Author bio line (names only Krishita Sanjay Choksi)
- [x] Ready-to-run public repo with this spec

## 8. Non-goals

- No operational detail of any kind.
- No doom prediction; no claim that current models are turnkey weapons.
- No call to halt the technology.
- No single-side policy advocacy.
