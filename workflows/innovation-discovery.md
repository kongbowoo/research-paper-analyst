# Workflow: Cross-Paper Innovation Discovery

## Objective
Identify evidence-backed research opportunities by synthesizing limitations and untested assumptions across papers.

## Step 1: Build a gap inventory
For each paper, extract:
- stated limitations
- assumptions
- unavailable telemetry
- scalability bottlenecks
- evaluation blind spots
- deployment barriers
- attacker adaptation or evasion risks

Do not treat every limitation as a novel research gap.

## Step 2: Cluster gaps
Group related gaps by:
- common technical cause
- deployment environment
- missing observable information
- resource bottleneck
- evaluation weakness
- conflicting empirical findings

Track how many papers support each gap and whether the papers are independent.

## Step 3: Form a research hypothesis
A useful hypothesis is falsifiable:
"If [observable condition], then [mechanism] will improve [measurable outcome] compared with [baseline], under [defined constraints]."

Avoid vague hypotheses such as "AI will improve detection."

## Step 4: Propose a mechanism
Specify:
- inputs and collection point
- feature extraction
- state/data structures
- algorithm and thresholds
- decision/action
- feedback/update loop
- fail-safe and rollback

## Step 5: Define validation
Include:
- baseline
- datasets or traffic generation
- benign and adversarial scenarios
- train/test separation if learning is used
- primary and secondary metrics
- latency/throughput/resource budgets
- ablation tests
- negative controls
- reproducibility requirements

## Step 6: Evaluate practical novelty
Assess:
- technical specificity
- difference from closest known approaches
- measurable effect
- implementation feasibility
- external observability
- evidence collection feasibility
- design-around possibilities

Use `references/patent-innovation.md` for patent-oriented screening.

## Step 7: Rank opportunities
Rank by:
- impact
- evidence strength
- feasibility
- time to prototype
- differentiation potential
- testability

Explain the ranking and uncertainty. Do not use an opaque score without rationale.

## Required output
For each shortlisted direction:
1. Candidate title
2. Evidence-backed gap
3. Supporting papers and locators
4. Hypothesis
5. Proposed technical mechanism
6. Data and implementation requirements
7. Experiment and acceptance criteria
8. Risks and alternative explanations
9. Patent-oriented angle, if requested
10. Next concrete action
