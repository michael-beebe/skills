## What it does

`distributed-correctness` follows one operation across participants, then changes the schedule to expose a missing guarantee.

## When to reach for it

Type `/distributed-correctness`, or the agent can select it for hangs, stale remote data, mismatched collectives and recovery.

## Common questions

**Why not add a barrier to stabilize the test?**

It can supply the missing ordering itself. A better test delays the acknowledgment and observes whether the original operation returns too soon.

## It's working if

- The report distinguishes local completion, remote placement and consumer visibility.
- A launcher timeout is not mistaken for successful error handling.

## Where it fits

Use with [diagnosing bugs](https://aihero.dev/skills-diagnosing-bugs). See [ask-matt](https://aihero.dev/skills-ask-matt) for related skills.
