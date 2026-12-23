## What it does

`benchmark-methodology` determines what a comparison can actually establish. It separates a comparison of default configurations from a comparison of equivalent communication paths.

## When to reach for it

Type `/benchmark-methodology`, or the agent can select it for benchmark design, performance figures and evaluation of scaling claims.

## Common questions

**Can lower latency coexist with lower bandwidth?**

Yes, for example when one plot measures a single completed operation and the other measures a batch. For identical fixed payloads and the same elapsed time definition, throughput is inversely proportional to time.

## It's working if

- A reader can reproduce the launch and recompute the units from raw samples.
- The report names the route, direction, window, timing boundaries and aggregation rule.

## Where it fits

Use before performance work and when reviewing experimental results. See [ask-matt](https://aihero.dev/skills-ask-matt).
