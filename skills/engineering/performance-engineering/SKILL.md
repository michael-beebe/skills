---
name: performance-engineering
description: Use to diagnose a measured slowdown or optimize a systems, HPC or accelerator critical path without weakening correctness.
---

# Performance engineering

Start with the workload, target metric, baseline revision and invariants that must not change. For an experimental comparison, call the Skill tool with "benchmark-methodology" when available.

1. Trace one representative operation through issue, queueing, execution, progress and completion. Identify overlapping phases before adding durations. Separate startup from steady state.
2. Rank likely limits using evidence: CPU cycles, memory traffic, interconnect bandwidth, queue pressure, synchronization, occupancy, register spills or lack of overlap. Predict a counter or timing change for each candidate.
3. Change one mechanism. Verify the intended path still executes. A faster call that shifts work to a later wait is not necessarily a faster operation.
4. Rerun the original workload, nearby sizes, a crossover case and an unaffected control. Include resource costs: helper threads, memory footprint, GPU resources and interference with useful computation.
5. Check delayed completion, contention and fallback paths before recommending the change. For a new threshold, show where it wins and loses and on which hardware.

Report raw before/after values, variation, regressions and unresolved causes. Label unmeasured changes as hypotheses. Do not generalize a single topology's optimum into a universal default.
