## What it does

`concurrency` explains which ordering guarantee rules out a bad observation and which participant must run for progress.

## When to reach for it

Type `/concurrency`, or the agent can select it for shared-memory races, synchronization, GPU scopes and lock-free algorithms.

## Common questions

**Is an atomic flag enough to publish a payload?**

Not by itself. The writer and reader need compatible ordering and scope covering the relevant memory and participants. The payload must also remain live.

## It's working if

- The explanation identifies the forbidden outcome and the specific ordering edge that prevents it.
- Stress runs are evidence, not a claim that all schedules were tested.

## Where it fits

Use during [diagnosis](https://aihero.dev/skills-diagnosing-bugs) or review. See [ask-matt](https://aihero.dev/skills-ask-matt) for distributed work.
