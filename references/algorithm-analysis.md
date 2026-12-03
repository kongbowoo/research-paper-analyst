# Algorithm Analysis Guide

For every central algorithm, document:

1. Purpose and place in the pipeline
2. Inputs, outputs, state, and parameters
3. Ordered steps and branching behavior
4. Equations and variable definitions
5. Pseudocode faithful to the source
6. Time/space complexity and assumptions
7. Initialization and update behavior
8. Edge cases and failure modes
9. Adversarial manipulation or evasion opportunities
10. Implementation and performance implications

State complexity variables before giving Big-O notation. If complexity is derived by the analyst rather than stated in the paper, label it.

For network security:
- detection unit and state cardinality
- packet/API fields observable at the deployment point
- encrypted payload limitations
- memory per flow/client/service
- throughput and latency impact
- spoofing and high-cardinality behavior
- baseline poisoning and expensive-path abuse
- separation of detection and enforcement
