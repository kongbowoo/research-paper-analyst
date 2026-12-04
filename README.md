# Research Paper Analyst

**A structured research workflow for turning academic papers into traceable evidence, reproducible experiments, and actionable technical ideas.**

[English](README.md) · [简体中文](README.zh-CN.md) · [繁體中文](README.zh-TW.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

![Version](https://img.shields.io/badge/version-2.0.0-blue) ![Language](https://img.shields.io/badge/language-5%20languages-brightgreen) ![License](https://img.shields.io/badge/license-see%20repository-lightgrey)

Research Paper Analyst is a modular Skill for the full research lifecycle: literature discovery, paper reading, evidence extraction, knowledge-base organization, cross-paper synthesis, experiment design, and patent-oriented technical ideation.

It is especially useful for technical research in **cybersecurity, DDoS, DNS, API security, AI Agent/LLM security, network protocols, traffic analysis, anomaly detection, and high-performance networking**. The workflow can also be applied to other research fields.

## Contents

- [What it helps you do](#what-it-helps-you-do)
- [Research workflow](#research-workflow)
- [Repository structure](#repository-structure)
- [Quick start](#quick-start)
- [Evidence and quality principles](#evidence-and-quality-principles)
- [Network and AI security focus](#network-and-ai-security-focus)
- [Expected deliverables](#expected-deliverables)

## What it helps you do

| Capability | What it does | Typical output |
|---|---|---|
| Literature discovery | Build search queries, select sources, screen and deduplicate papers | Search strategy and prioritized paper list |
| Deep paper reading | Reconstruct the problem, threat model, method, architecture, and evaluation | Structured paper analysis |
| Evidence extraction | Tie claims to pages, sections, figures, tables, and equations | Claim-to-source evidence ledger |
| Research knowledge base | Normalize paper records, tags, datasets, metrics, and relationships | Searchable structured records |
| Cross-paper synthesis | Compare methods, assumptions, datasets, metrics, and limitations | Comparison matrix and research gaps |
| Experiment planning | Turn hypotheses into reproducible test plans | Experiment plan and acceptance criteria |
| Innovation discovery | Derive testable mechanisms from evidence-backed gaps | Technical proposals and patent-oriented disclosure outline |

## Research workflow

The Skill combines four workflows into an iterative research loop:

1. **Discover** — define the research question, create complementary query families, search suitable scholarly sources, screen results, and record coverage limitations.
2. **Read** — verify the paper/version, reconstruct its technical approach, and extract evidence with precise source locators.
3. **Organize** — create normalized records and connect papers through explicit relationships such as `supports`, `extends`, `compares_with`, and `contradicts`.
4. **Synthesize and innovate** — identify agreements, contradictions, and untested assumptions; formulate falsifiable hypotheses and validation experiments.

For details, see the files in [`workflows/`](workflows/).

## Repository structure

```text
.
├── SKILL.md
├── README.md
├── README.zh-CN.md
├── workflows/
│   ├── literature-discovery.md
│   ├── deep-paper-reading.md
│   ├── knowledge-base.md
│   └── innovation-discovery.md
├── references/
│   ├── source-quality.md
│   ├── algorithm-analysis.md
│   ├── experiment-evaluation.md
│   └── patent-innovation.md
├── templates/
│   ├── paper-record.json
│   ├── research-synthesis.md
│   └── experiment-plan.md
├── schemas/
│   ├── paper.schema.json
│   └── claim-evidence.schema.json
└── examples/
    └── example-prompts.md
```

## Quick start

### Use with a Skill-compatible assistant

1. Clone or download this repository.
2. Make the Skill directory available to your assistant using its supported Skill installation/import mechanism.
3. Start with a task such as:
   - "Find recent research on network-side detection of Agent/API resource-exhaustion attacks."
   - "Analyze this paper and extract its threat model, algorithm, datasets, metrics, and limitations."
   - "Compare these papers and identify evidence-backed research gaps."
   - "Turn this research gap into a falsifiable experiment and a technical proposal."

The main entry point is [`SKILL.md`](SKILL.md). It explains how to select workflows, apply the evidence labels, and choose the appropriate output format.

### Use the files independently

The workflows, references, templates, and JSON schemas are plain Markdown and JSON. They can be adapted to a local research process or another assistant/tooling environment.

## Evidence and quality principles

Research outputs should be auditable, not just persuasive.

- **Separate evidence from interpretation.** Distinguish paper facts, author claims, analysis, inference, proposals, and unverified statements.
- **Preserve source locations.** Record page, section, figure, table, or equation references whenever available.
- **Do not invent details.** Never fabricate paper metadata, experimental results, formulas, datasets, citations, or implementation availability.
- **Compare like with like.** Check threat models, datasets, data splits, metrics, hardware, and evaluation conditions before comparing results.
- **State search limits.** A search result set is not automatically an exhaustive literature review.
- **Make hypotheses falsifiable.** Proposed mechanisms should have measurable outcomes, baselines, and test conditions.
- **Be explicit about uncertainty.** Mark inaccessible full text, missing evidence, and assumptions.

## Network and AI security focus

For security research, the workflow explicitly examines:

- Attacker capabilities, objectives, and target assets
- Observation point and available telemetry
- Detection unit: packet, flow, session, client, API key, tenant, service, or time window
- False-positive risk under legitimate bursts and workload shifts
- Detection latency, throughput, resource overhead, and enforcement behavior
- Evasion resistance, rollback, and collateral impact
- Reproducibility and external testability

For Agent/API resource-exhaustion research, it can analyze observable request sequences, tool-call patterns when exposed in API metadata, concurrency, retries, fan-out, and request/resource-feedback correlation. It does **not** assume access to hidden model reasoning or internal runtime state when the deployment only exposes network packets and API request information.

## Expected deliverables

Depending on the task, the Skill can produce:

- A scoped literature-search plan and prioritized reading list
- A structured technical analysis for each paper
- A source-linked claim/evidence ledger
- A cross-paper comparison matrix and research-gap analysis
- A reproducible experiment plan with baselines and acceptance criteria
- A technical innovation proposal with assumptions, implementation steps, risks, and validation methods
- A patent-oriented technical disclosure outline and prior-art search plan

Patent-oriented outputs are technical research support, **not legal advice or a determination of novelty, inventiveness, or patentability**.

## Contributing

Improvements are welcome, especially:
- Additional domain workflows and evaluation checklists
- Better structured extraction schemas
- Reproducible examples and test cases
- Corrections to technical descriptions and source-traceability guidance

When contributing, keep claims evidence-backed, preserve the distinction between facts and proposals, and document material changes to schemas or templates.

---

**Start here:** [`SKILL.md`](SKILL.md) · **简体中文：** [`README.zh-CN.md`](README.zh-CN.md) · **繁體中文：** [`README.zh-TW.md`](README.zh-TW.md) · **日本語：** [`README.ja.md`](README.ja.md) · **한국어：** [`README.ko.md`](README.ko.md)
