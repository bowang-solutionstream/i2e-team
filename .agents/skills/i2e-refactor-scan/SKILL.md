---
name: i2e-refactor-scan
description: Run a read-only refactor scan of an existing project when asked to find and rank improvements across performance, code simplicity, edge cases, architecture, and engineering polish.
---

# I2E Refactor Scan

Inspect the requested project or area read-only. Record the revision, scope, important user workflows, supported contracts, and available checks. Read relevant project guidance, properties, rules, and known failures. Use representative test data and an isolated copy when running a check that can write state.

## Five questions

1. **Could this code run 100× faster?** Profile a representative operation to locate the bottleneck. Treat 100× as a hypothesis. Record the workload, environment, and baseline. Propose a check that compares latency, throughput, or resource use under the same conditions while checking output correctness.
2. **Could we cut the code in half while keeping all the functionality?** Find duplicate logic, needless branches, or abstractions that can go. Treat 50% as a hypothesis. Identify the callers, error behavior, and older data that must still work. Propose replaying the same cases against both versions to detect behavior changes.
3. **What edge cases and logic flaws could we be missing?** Trace relevant input boundaries, state changes, retries, concurrency, and partial failures against the project's invariants. Reproduce suspected flaws where feasible. Propose targeted regression or property checks and record which cases remain unverified.
4. **With unlimited time to rethink it, how would we approach the technical solution?** Revisit assumptions under real product and operating constraints. Compare keeping the current design, making an incremental change, and redesigning it. Weigh migration, operating cost, and reversibility. Test the assumption most likely to change the decision when feasible.
5. **What would top-tier engineering polish improve?** Walk important workflows and identify friction for users, operators, and maintainers. Prioritize observable behavior such as recovery, clarity, and accessibility. For visible acceptance checkpoints, pair screenshots with assertions or recorded expected and observed behavior.

## Report

Summarize what each question surfaced and what you checked. Distinguish observed findings, hypotheses, and evidence gaps. Deduplicate and rank worthwhile work by impact, confidence, effort, and risk.

For each ranked finding, give the affected behavior, evidence or source location, the smallest worthwhile change, and an acceptance check someone else can rerun. Include the measured baseline and proposed target where applicable, the behavior that must be preserved, and any open verification gap. Say when the evidence supports keeping the current design.

## Carry into I2E delivery

Use this question in ordinary I2E planning and handoff.

> What is the smallest change that fully solves the problem, and what evidence proves it works and preserves the behavior we still rely on?

When a finding is selected for implementation, pass its evidence and acceptance checks to the chosen I2E profile for scoping, risk routing, and independent verification.
