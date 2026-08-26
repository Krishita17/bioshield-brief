# BioShield Brief

**AI in Biosecurity: Dual-Use Risks and Governance Gaps** — a short, rigorously-sourced explainer that maps the dual-use risks of AI in biosecurity and the governance gaps, written from a **security-engineer's perspective**.

> **Scope note:** This is a **defensive, non-operational** policy explainer. It discusses risk *categories* and *policy responses* at a conceptual level only — no methods, pathways, or any content that provides uplift toward harm. See [`brief/bioshield-brief.md` §8](brief/bioshield-brief.md).

## Why this exists

Fellowships at the AI–biotech intersection want to see reasoning across both fields *and* governance. This brief plants a flag in biosecurity policy from an AI + medical-device-security background — the differentiator is a **security-engineering lens** (threat modeling, defense-in-depth, least privilege, provenance, red-teaming) applied to a domain usually dominated by life scientists and policy generalists.

It answers three questions:
1. **How is AI changing biosecurity risk?** — the dual-use tension.
2. **Where are the governance gaps?** — the oversight *stack with seams*.
3. **What does a security-engineering mindset add?** — the signature translation table.

## Contents

| Path | What it is |
|---|---|
| [`paper/bioshield-brief-ieee.pdf`](paper/bioshield-brief-ieee.pdf) | **IEEE-formatted paper (PDF)** — two-column conference style |
| [`paper/bioshield-brief-ieee.tex`](paper/bioshield-brief-ieee.tex) | LaTeX source (IEEEtran); rebuild with `tectonic` |
| [`brief/bioshield-brief.md`](brief/bioshield-brief.md) | The full explainer (~2,300 words, fully cited) |
| [`brief/executive-summary.md`](brief/executive-summary.md) | One-page abstract |
| [`figures/security-translation-table.md`](figures/security-translation-table.md) | **Signature figure** — security ↔ biosecurity translation |
| [`figures/dual-use-tension.mmd`](figures/dual-use-tension.mmd) | Fig 1 — the dual-use tension (Mermaid) |
| [`figures/governance-gap-map.mmd`](figures/governance-gap-map.mmd) | Fig 2 — governance-gap map (Mermaid) |
| [`figures/pace-mismatch.svg`](figures/pace-mismatch.svg) | Fig 3 — capability-vs-governance pace mismatch (SVG) |
| [`docs/writing-spec.md`](docs/writing-spec.md) | The reproducible writing spec |

Mermaid `.mmd` figures render on GitHub via the [Mermaid Live Editor](https://mermaid.live) or any Mermaid-enabled Markdown viewer.

**Rebuilding the IEEE PDF:** `cd paper && tectonic bioshield-brief-ieee.tex` (installs the IEEEtran class automatically on first run; no full TeX distribution needed).

## Sourcing

Every non-obvious claim is dated and cited to primary/official sources where possible (executive orders, agency frameworks, frontier-lab policies, treaty bodies, and think-tank analysis). Because this is a live, fast-moving governance topic, **refresh citations before major reuse.** Full reference list is in the [brief](brief/bioshield-brief.md#references).

## Author

**Krishita Sanjay Choksi** — sole author and maintainer. Work at the intersection of AI and security engineering, with prior work in healthcare and medical-device cybersecurity.

## License

Text and figures © Krishita Sanjay Choksi, released under [CC BY 4.0](LICENSE). Attribution required. See [`CITATION.cff`](CITATION.cff) for citation metadata.
