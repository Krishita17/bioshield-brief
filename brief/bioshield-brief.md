# AI in Biosecurity: Dual-Use Risks and Governance Gaps

*A security-engineer's map of where AI is changing biological risk, where oversight hasn't caught up, and what a defense-in-depth mindset adds to the debate.*

**Author:** Krishita Sanjay Choksi
**Version:** 1.0 · **Last updated:** August 2026
**Scope note:** This brief is intentionally **non-operational and defensive**. It discusses risk *categories* and *policy responses* at a conceptual level. It contains no methods, pathways, or any detail that could provide uplift toward harm. See the [Responsible-scope note](#8-responsible-scope-note).

---

## 1. Why this is a now-problem

Two exponentials are converging. Artificial-intelligence systems are getting rapidly more capable at reasoning over technical domains, and biology is getting cheaper, faster, and more programmable. Where those curves cross sits a governance problem that is genuinely hard — not because anyone disagrees that pandemics are bad, but because the *same* capabilities that compress years off drug discovery, vaccine design, and diagnostics can, in principle, lower the barrier to causing biological harm.

This is the dual-use tension in one sentence: **you cannot keep the benefit and delete the risk, because they are two faces of the same capability.** A protein-structure model that accelerates a cancer therapeutic is not a different artifact from one that a malicious actor might misuse — it is the same artifact, pointed at a different goal. That is why "just ban it" is not an available move, and why this is a security-engineering problem rather than a prohibition problem.

The policy world now treats this as urgent. In 2024–2025 the United States rewrote its core biosecurity oversight instruments; frontier AI developers published capability thresholds naming biological weapons explicitly; and the topic moved onto the agenda of the Biological Weapons Convention. This brief maps that landscape, locates the gaps, and argues that a security-engineering lens — threat modeling, defense-in-depth, least privilege, provenance, red-teaming — is an underused source of governance mechanisms.

## 2. What is actually changing — the capability landscape

It helps to separate three distinct AI capability categories, each with a real benefit and a distinct dual-use concern. Framing each as **capability → benefit → concern** keeps the discussion honest and non-operational.

**Biological design tools (BDTs).** These are models trained on biological sequence and structure data to predict and design proteins and other biomolecules — the class that includes systems like DeepMind's AlphaFold 3.[^1] *Benefit:* they compress the design-test cycle for enzymes, antibodies, and therapeutics. *Concern:* the review literature now describes "dual-use capabilities of concern" specific to biological AI models — the worry is less about knowledge and more about *design capability* that could, in principle, be steered toward harmful properties.[^2]

**Large language models as knowledge accelerants.** *Benefit:* an LLM can tutor a student, summarize a literature base, or troubleshoot a protocol. *Concern:* the same fluency can lower the knowledge and planning barrier for someone without formal training. This is why frontier developers and evaluators frame the risk as *uplift* — how much a model raises a given actor above the baseline they could reach with a search engine and a textbook.[^3][^4]

**Lab automation and agentic tools.** *Benefit:* cloud labs and automated workflows democratize legitimate research. *Concern:* increasing autonomy shortens the human-in-the-loop, which matters when we design controls that assume a person is making each decision.

The honest summary: **the strongest near-term evidence is about knowledge and planning uplift, while design-tool risk is more speculative but higher-consequence.** A serious brief should hold both without conflating them — and, deliberately, without cataloguing *how* any of it could be misused.

## 3. The dual-use core: why governance is hard

If the benefit and the risk were separable, policy would be easy: allow the good, forbid the bad. They are not. Three structural features make this domain resistant to clean solutions.

- **Inseparability.** The capability is the same regardless of intent. Governance must therefore act on *access, context, and use* rather than on the existence of the capability.
- **Diffusion.** Model weights, methods, and biological knowledge spread. Once a capability exists, containment is partial at best, so oversight has to be layered rather than singular.
- **The pace mismatch (a Collingridge problem).** Early on, a technology is easy to shape but its risks are unclear; by the time the risks are clear, the technology is entrenched and hard to change. Regulation written for last year's capability is structurally behind.

Security engineers live inside exactly this kind of irreducible tradeoff every day. We do not get to eliminate attack surface; we manage it. That instinct — *assume the capability exists, design layered controls around access and use, and instrument everything so you can detect failure* — is the transferable idea this brief develops in [Section 5](#5-a-security-engineers-lens).

## 4. The governance gaps (the analytical center)

The most useful way to see the gaps is as a **stack with seams**. Oversight in this space is distributed across several actors, and the failures tend to live *between* them rather than inside any one.

**Layer 1 — Model developers.** Frontier labs now publish capability frameworks that name biological risk. Anthropic's Responsible Scaling Policy defines CBRN capability thresholds and reports having implemented its ASL-3 safeguards for chemical and biological risks in May 2025; OpenAI's Preparedness Framework tracks analogous misuse categories.[^5][^6] *Gap:* these are **voluntary, self-administered, and non-uniform.** Thresholds and evaluation methods differ between labs, and there is no external body that must sign off before deployment.

**Layer 2 — Biological design-tool providers.** BDTs are governed far more lightly than frontier LLMs. Much of the published safety-evaluation scaffolding — the Frontier Model Forum's taxonomy of AI-bio evaluations (December 2024) and its proposed biosafety thresholds (May 2025) — was built with LLMs in mind.[^7][^8] *Gap:* the design-tool layer is a **relative blind spot**, evaluated with frameworks that were not designed for it.

**Layer 3 — DNA synthesis screening.** When a design becomes a physical order, synthesis providers are the natural chokepoint. The 2024 OSTP *Framework for Nucleic Acid Synthesis Screening* asked providers to screen orders for sequences of concern and verify customer legitimacy as a condition of federal funding.[^9] Executive Order 14292 (May 2025) then directed OSTP to revise or replace that framework within 90 days.[^10] *Gap:* screening is **largely voluntary, incompletely adopted, and unevenly enforced** — analysts warn that implementation gaps could undermine the whole scheme, benchtop synthesis devices weaken the chokepoint, and the mid-2025 revision cycle left the standard in flux.[^11]

**Layer 4 — Research oversight and publication.** The 2024 U.S. policy on Dual-Use Research of Concern and Pathogens with Enhanced Pandemic Potential (DURC/PEPP) took effect in May 2025, then was itself slated for revision under the same May 2025 executive order.[^12] *Gap:* DURC review is **institution-by-institution**, publication norms are self-policed by journals and funders, and AI-specific dual-use research falls awkwardly between "life sciences" and "computer science" review pipelines.

**Layer 5 — International coordination.** The Biological Weapons Convention is the treaty backbone, but it has **never had a standing verification mechanism** and has been unable to agree on one since the 1970s.[^13] Its 2025 working-group sessions in Geneva took up emerging technology and verification, and AI-assisted verification is expected to be a theme of the 2026 Review Conference.[^14] In parallel, the UN General Assembly established an Independent International Scientific Panel on AI and a Global Dialogue on AI Governance.[^1] *Gap:* these tracks are **young, non-binding, and only loosely connected to the biosecurity ones.**

The pattern across all five layers is the same: individual layers are improving, but **the seams between them are the exposure.** A capability created at Layer 1 or 2, ordered through a weak point at Layer 3, using research normalized at Layer 4, in a country outside the reach of Layer 5, is a path no single regulator owns. Mapping and closing seams is a discipline security engineers already have a name for.

## 5. A security-engineer's lens (the differentiator)

Biosecurity governance is usually written by life scientists and policy generalists. A medical-device / healthcare-security background contributes a different vocabulary — one built for exactly this shape of problem: a powerful capability you cannot remove, an adversary you must assume, and a system you must make *safe enough* rather than *risk-free*. The mapping is surprisingly direct.

| Security-engineering concept | Biosecurity-governance analogue | What the analogy buys you |
|---|---|---|
| **Threat modeling** (enumerate actors, assets, attack surface) | Structured capability & misuse-chain risk assessment | A shared, honest map of *who* and *what* — before arguing about controls |
| **Defense-in-depth** (no single control is trusted) | Layered oversight across the model→design→synthesis→publication stack | Resilience when any one layer fails — which it will |
| **Least privilege / access control** | Know-Your-Customer for synthesis and compute; gated model access | Match capability to demonstrated need and accountability |
| **Input validation** | DNA synthesis sequence-of-concern screening | Treat every order as untrusted until screened — the classic chokepoint |
| **Audit logging & provenance** | Documented model evaluations, eval provenance, synthesis records | You cannot investigate or improve what you did not record |
| **Red-teaming / pen-testing** | Adversarial capability evaluations of frontier models | Find the failure before an adversary does; measure *uplift*, not vibes |
| **Incident reporting / CVE disclosure** | Biosafety near-miss and incident reporting; coordinated disclosure | Turn private failures into shared, structural learning |
| **Secure-by-design / shift-left** | Safety evaluated pre-deployment, not bolted on after release | Cheaper, stronger controls when built in from the start |

Read down the right column and the governance gaps of [Section 4](#4-the-governance-gaps-the-analytical-center) re-describe themselves in operational security terms. "Voluntary, non-uniform lab commitments" is *inconsistent access control with no external audit*. "Incompletely adopted synthesis screening" is *input validation you can bypass by routing around the validator.* "No BWC verification" is *a trust boundary with no monitoring.* The lens does not magically solve the policy; it gives the debate a rigorous shared language and imports decades of hard-won lessons about layered, auditable, assume-breach systems.

Two cautions keep the analogy honest. First, biology is not software: you cannot patch a released pathogen, so the emphasis has to shift even further toward *prevention and provenance* over *response*. Second, KYC and access controls carry real civil-liberties and open-science costs; a security engineer's job includes naming those costs, not waving them away.

## 6. Toward better governance (the range of options)

Responsible experts disagree on the mix, and this brief takes no single side. The productive framing is a set of tensions to be balanced, with directions that map cleanly onto the security concepts above.

- **Make evaluation less voluntary and more comparable.** Shared benchmarks and third-party red-teaming — the direction of RAND's biological-knowledge benchmarking and the UK AI Security Institute's multi-year evaluation program — move labs from self-report toward *audit*.[^4][^15] *Tension: safety assurance vs. openness and competitive cost.*
- **Harden the synthesis chokepoint.** Universal (not funding-conditional) screening, attention to benchtop devices, and verifiable provider standards strengthen the strongest physical control point.[^11] *Tension: security vs. cost, speed, and legitimate access.*
- **Extend oversight to the design-tool layer**, rather than governing BDTs with LLM-shaped frameworks.[^2][^7] *Tension: precaution vs. chilling biomedical innovation.*
- **Connect the international tracks.** Link the BWC's verification discussions to the UN's new AI-governance bodies so the biosecurity and AI conversations stop running on separate rails.[^13][^14] *Tension: national control vs. multilateral coordination.*

The through-line is *defense-in-depth*: no single one of these is sufficient, and betting everything on one layer is exactly the failure mode security engineering teaches you to avoid.

## 7. What this brief is not

It is not a prediction of doom, and not a claim that today's models are turnkey weapons — the current evidence is strongest for *knowledge/planning uplift* and weaker (though higher-consequence) for *design capability*, and honest governance should track that distinction rather than collapse it. It is also not a call to halt the technology, whose biomedical upside is enormous. It is an argument that the *seams* in a distributed oversight system are the real exposure, and that security engineering is an underused toolkit for finding and closing them.

## 8. Responsible-scope note

- **Purpose:** education and governance analysis for a policy and fellowship audience.
- **Scope limit:** intentionally **non-operational** — this brief discusses risk categories and policy responses only. It contains no methods, pathways, agents, or any content that provides uplift toward biological harm. Capability categories are named at the level a policymaker needs and no lower.
- **Stance:** defensive and evenhanded — it surfaces tensions and presents the range of expert positions rather than advocating a single contested one.

---

## References

Sources are dated because this field moves quickly; where experts disagree, the brief says so rather than picking a side. Accessed August 2026.

[^1]: The Council on Strategic Risks, "2025 AIxBio Wrapped: A Year in Review and Projections for 2026" (Dec 22, 2025) — covers AlphaFold-class biological design tools and the UN's new AI-governance bodies. https://councilonstrategicrisks.org/2025/12/22/2025-aixbio-wrapped-a-year-in-review-and-projections-for-2026/
[^2]: "Dual-use capabilities of concern of biological AI models," PMC (2025). https://pmc.ncbi.nlm.nih.gov/articles/PMC12061118/
[^3]: Belfer Center for Science and International Affairs, "The Dual-Use Frontier of AI-Enabled Biotechnology" (2025). https://www.belfercenter.org/research-analysis/dual-use-frontier-ai-enabled-biotechnology-civilian-opportunities-national
[^4]: RAND Corporation, "Toward Comprehensive Benchmarking of the Biological Knowledge of Frontier Large Language Models" (RR-A3797-1, 2025). https://www.rand.org/pubs/research_reports/RRA3797-1.html
[^5]: Anthropic, "Responsible Scaling Policy," v2.1 (effective Mar 31, 2025) and subsequent updates; CBRN capability thresholds and ASL-3 safeguards for chemical/biological risk (implemented May 2025). https://www.anthropic.com/responsible-scaling-policy
[^6]: OpenAI, "Preparedness Framework" — tracked misuse categories including biological threats. https://openai.com/safety/preparedness
[^7]: Frontier Model Forum, "Preliminary Taxonomy of AI-Bio Safety Evaluations" (Dec 20, 2024). https://www.frontiermodelforum.org/updates/issue-brief-preliminary-taxonomy-of-ai-bio-safety-evaluations/
[^8]: Frontier Model Forum, "Frontier AI Biosafety Thresholds" (May 12, 2025) and AI-Bio Workstream. https://www.frontiermodelforum.org/workstreams/ai-bio-workstream/
[^9]: OSTP, "Framework for Nucleic Acid Synthesis Screening" (April 2024; HHS/ASPR document Sep 2024). https://aspr.hhs.gov/S3/Documents/OSTP-Nucleic-Acid-Synthesis-Screening-Framework-Sep2024.pdf
[^10]: The White House, Executive Order 14292, "Improving the Safety and Security of Biological Research" (May 5, 2025). https://www.whitehouse.gov/presidential-actions/2025/05/improving-the-safety-and-security-of-biological-research/
[^11]: "Why implementation gaps could undermine synthetic nucleic acid oversight," Frontiers in Bioengineering and Biotechnology (2025). https://www.frontiersin.org/journals/bioengineering-and-biotechnology/articles/10.3389/fbioe.2025.1689753/full
[^12]: ASPR, "Dual Use Research of Concern Oversight Policy Framework"; 2024 DURC/PEPP policy effective May 6, 2025, revised under EO 14292. https://www.aspr.gov/readiness-response/medical-countermeasures-biodefense/s3/high-consequence-research-oversight/dual-use-research-concern-oversight-policy
[^13]: Lieber Institute, West Point, "Biological Weapons: Why Strengthening the BWC Matters Now" (2025). https://lieber.westpoint.edu/biological-weapons-why-strengthening-bwc-matters-now/
[^14]: UNODA, "BWC Working Group on the Strengthening of the Convention — Sixth Session" (Geneva, opened Aug 11, 2025); Meeting of States Parties, Dec 15–17, 2025. https://meetings.unoda.org/bwc-/biological-weapons-convention-working-group-on-the-strengthening-of-the-convention-sixth-session-2025
[^15]: AI Security Institute (UK), "Frontier AI Trends Report" (Dec 2025) — public synthesis of two years of frontier-model evaluations across cyber, chemistry & biology, autonomy, and safeguards. https://www.aigl.blog/ai-security-institute-frontier-ai-trends-report-december-2025/

---

*Author bio.* **Krishita Sanjay Choksi** works at the intersection of AI and security engineering, with prior work in healthcare and medical-device cybersecurity. This brief applies a security-engineering lens — threat modeling, defense-in-depth, least privilege, provenance, and red-teaming — to biosecurity governance. It is a defensive, non-operational policy explainer.
