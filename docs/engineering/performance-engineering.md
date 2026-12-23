## What it does

`performance-engineering` connects a measured bottleneck to a testable change. It tracks costs that move to later calls or other processors.

## When to reach for it

Type `/performance-engineering`, or the agent can select it when investigating throughput, latency, scaling or resource consumption.

## Common questions

**Is faster submission a faster transfer?**

Not necessarily. If more work moves into the final wait, measure the same completed operation on both revisions.

## It's working if

- You see a predicted change in counters or timings and a check against an unaffected workload.
- Regressions and resource costs appear alongside the improvement.

## Where it fits

Use during [diagnosis](https://aihero.dev/skills-diagnosing-bugs). See [ask-matt](https://aihero.dev/skills-ask-matt) for experimental design.
