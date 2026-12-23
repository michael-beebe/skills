## What it does

`production-readiness` separates release blockers from follow-up work and identifies what would justify removing each workaround.

## When to reach for it

Type `/production-readiness`, or the agent can select it for a release assessment or hardening review.

## Common questions

**Is a fallback technical debt?**

Not necessarily. When a device cannot perform an operation, a tested fallback can be the only correct implementation. An undocumented fallback that makes unsupported performance claims look valid is a different problem.

## It's working if

- Each blocker has evidence, impact and a concrete acceptance check.
- The report makes no deployment decision on your behalf.

## Where it fits

Use after [code review](https://aihero.dev/skills-code-review) and before release approval. See [ask-matt](https://aihero.dev/skills-ask-matt).
