# AI Safety Reading Portfolio

A public record of my engagement with selected research in AI safety, mechanistic interpretability, deceptive alignment, and frontier AI governance.

The aim is not to collect reading checkmarks. Each paper entry will develop into notes that make my understanding inspectable: what I think the paper argues, how its methods work, what I find convincing or uncertain, and which questions I would investigate further.

## Reading list

| Paper | Area | Status | Notes |
|---|---|---|---|
| [AGI safety from first principles](https://www.alignmentforum.org/s/mzgtmmTKKn5MuCzFJ) — Richard Ngo | AI safety theory | Planned | [Notes](theory/agi-safety-from-first-principles.md) |
| [A mathematical framework for transformer circuits](https://transformer-circuits.pub/2021/framework/index.html) — Nelson Elhage et al. | Mechanistic interpretability | Planned | [Notes](mechanistic-interpretability/transformer-circuits-framework.md) |
| [Scaling monosemanticity: extracting interpretable features](https://transformer-circuits.pub/2024/scaling-monosemanticity/index.html) — Adly Templeton et al. | Sparse autoencoders | Planned | [Notes](mechanistic-interpretability/scaling-monosemanticity.md) |
| [Sleeper agents: training deceptive LLMs that persist through safety training](https://arxiv.org/abs/2401.05566) — Evan Hubinger et al. | Deceptive alignment | Planned | [Notes](deceptive-alignment/sleeper-agents.md) |
| [Frontier AI regulation: managing emerging risks to public safety](https://arxiv.org/abs/2307.03718) — Markus Anderljung et al. | AI governance | Planned | [Notes](governance/frontier-ai-regulation.md) |

**Status convention:** Planned = not yet documented here; In progress = actively reading and annotating; Notes drafted = a first version exists; Reviewed = notes have been checked against the source and revised. Status describes this repository, not a claim that reading can be independently proven.

## Evidence and method

For each paper, I intend to maintain:

1. **Source-linked annotations** — public annotations tied to specific passages, where supported.
2. **A structured reading note** — research question, central claims, methods, technical details, limitations, and takeaways.
3. **Independent reconstruction** — explanations written in my own words, including equations or mechanisms where relevant.
4. **Critical engagement** — uncertainties, counterarguments, assumptions, and unresolved questions.
5. **A reading log** — a dated record of progress and revisions.

Public annotations: [Hypothes.is](https://hypothes.is/) *(add your public profile or group link once configured).*

These materials are evidence of engagement and understanding, not cryptographic proof of having read a paper. Git history provides a public revision trail, but commit timestamps should not be treated as proof of when the underlying reading occurred.

## Repository structure

    .
    ├── README.md
    ├── reading-log.md
    ├── methodology.md
    ├── templates/
    │   └── paper-notes-template.md
    ├── theory/
    │   └── agi-safety-from-first-principles.md
    ├── mechanistic-interpretability/
    │   ├── transformer-circuits-framework.md
    │   └── scaling-monosemanticity.md
    ├── deceptive-alignment/
    │   └── sleeper-agents.md
    └── governance/
        └── frontier-ai-regulation.md

## How to use these notes

The paper notes are working documents. Empty prompts are intentional: they will be completed during and after reading, rather than filled from secondary summaries. Any interpretation, criticism, or connection is my own unless explicitly attributed.

If you spot an error or have a useful counterpoint, feel free to open an issue or discussion.
