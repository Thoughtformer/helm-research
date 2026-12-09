# AI systems research
### An exploratory engineering case study (2026)

**Status: research record retained; standalone product direction not established.** This public repository documents a private, AI-assisted automation experiment formerly called **Helm**, with an internal controls component historically called **Escapement**. These are historical labels, not products being offered or proposed public brands.

[Personal portfolio](https://thoughtformer.github.io/) · [Case study](https://thoughtformer.github.io/helm/) · [Research notes](RESEARCH_NOTES.md) · [Milestones](MILESTONES.md)

**License:** Original writing is licensed under [CC BY 4.0](LICENSE) (third-party references keep their original licenses).

![AI systems research case study preview](assets/helm-case-study-preview.png)

## Why I explored it

I wanted to understand whether existing hardware, open-source components, and AI tools could support useful work without disproportionate cost or complexity. Building a prototype exposed more fundamental questions: who authorizes actions, what can be verified independently, and how should a system communicate incomplete or unreliable results?

## What was built and examined

The private engineering repository includes a local interface and bridge, narrow record-reconciliation and service-health tasks, explicit file/network/action boundaries, evidence and receipts, and limited provider-connection work. Some narrow deterministic and synthetic tests passed.

**Those results do not establish** a general-purpose assistant, reliable live planning, production-grade safeguards, a broadly qualified model, or an independently usable product. A live planning attempt ended without a usable plan; Windows installation and broader tests revealed blockers. The underlying code and evaluation evidence are private, so this showcase is **not independently reproducible** from these pages.

## What changed

Competitive research revealed substantial overlap with established agent orchestration, approval, and evaluation products. A distinct customer problem and economic advantage were not established. With limited resources, I chose **not to continue presenting the prototype as a prospective standalone product** or invest in an unvalidated niche. The engineering and lessons remain available for future, separately scoped work if a real need warrants them.

This is a scope and positioning decision, **not** a claim that another product was technically superior in a controlled comparison.

## Lessons worth retaining

- **Execution is not competence.** A task running and producing a receipt does not mean its answer is correct.
- **Approval needs boundaries.** A model proposing an action is different from a person approving exactly what may run.
- **Testing has limits.** Structural checks, simulated tasks, and unequal-tool comparisons cannot prove live effectiveness or economic value.
- **Usability needs evidence.** Passing targeted tests did not overcome all installation and operator-acceptance barriers.
- **A market matters.** Interesting engineering is not sufficient reason to build a product.

[Read the case notes and limits](RESEARCH_NOTES.md) · [See the chronology](MILESTONES.md)

## My role, assistance, and provenance

I set direction and requirements, assessed alternatives, tested workflows, challenged results, and guided revisions. AI tools substantially assisted with engineering, analysis, and writing, including these public summaries. I do not claim independent authorship of all code or established research expertise.

The private implementation reused upstream **StarNet** components with their own authorship and license boundaries. No reused work is claimed as an original implementation. This public repo is a **documentation-only case study**, not a source release.

**Research boundaries:** no peer-reviewed publication, commercial deployment, general safety guarantee, qualified adaptive routing, or successful end-to-end general AI planning has been demonstrated. Research uncertainty remains explicit.

**Editorial revision:** November 15, 2026. No new experiments or runtime changes were performed by this presentation revision.
