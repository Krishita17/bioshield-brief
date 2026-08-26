# Signature Figure — Security-Engineering ↔ Biosecurity-Governance Translation

*The core contribution of the BioShield Brief. It reads a mature, decades-old discipline (security engineering) onto a young one (AI-biosecurity governance), and shows that most "governance gaps" are recognizable security anti-patterns with known countermeasures.*

**Author:** Krishita Sanjay Choksi

| # | Security-engineering concept | Biosecurity-governance analogue | What the analogy buys you |
|---|---|---|---|
| 1 | **Threat modeling** — enumerate actors, assets, and attack surface before choosing controls | Structured capability & misuse-chain risk assessment | A shared, honest map of *who* and *what* before arguing about controls |
| 2 | **Defense-in-depth** — never trust a single control | Layered oversight across model → design-tool → synthesis → publication → treaty | Resilience when any one layer fails — and one always will |
| 3 | **Least privilege / access control** | Know-Your-Customer for DNA synthesis and compute; gated model access | Capability matched to demonstrated need and accountability |
| 4 | **Input validation** — untrusted until proven safe | DNA synthesis sequence-of-concern screening | The chokepoint pattern: validate every order before it becomes physical |
| 5 | **Audit logging & provenance** | Documented model evaluations, eval provenance, synthesis transaction records | You cannot investigate or improve what you did not record |
| 6 | **Red-teaming / penetration testing** | Adversarial capability evaluations of frontier models | Find failure before an adversary does; measure *uplift*, not vibes |
| 7 | **Incident reporting / coordinated disclosure (CVE)** | Biosafety near-miss reporting; coordinated vulnerability disclosure | Turn private failures into shared, structural learning |
| 8 | **Secure-by-design / shift-left** | Safety evaluated pre-deployment, not bolted on after release | Cheaper, stronger controls when built in from the start |

## How to read it

Read the **right two columns as a re-description of the governance gaps**:

- "Voluntary, non-uniform lab commitments" → *inconsistent **access control** with no external **audit*** (rows 3, 5).
- "Incompletely adopted synthesis screening" → ***input validation** an adversary can route around* (row 4).
- "No BWC verification mechanism" → *a **trust boundary** with no **monitoring*** (rows 2, 5).

## Two honest cautions (keep the analogy from over-reaching)

1. **Biology is not software.** You cannot patch a released pathogen. The weight must shift even further toward *prevention and provenance* than in classic infosec, where response and rollback are often available.
2. **Controls have costs.** KYC and access gating carry real civil-liberties and open-science costs. A security engineer's job includes *naming* those costs — not waving them away.

*This table is original conceptual analysis and is intentionally non-operational.*
