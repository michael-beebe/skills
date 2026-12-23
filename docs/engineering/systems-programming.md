## What it does

`systems-programming` checks low-level changes against the contracts that survive a refactor: binary compatibility, ownership, resource lifetime and execution cost.

## When to reach for it

Type `/systems-programming`, or the agent can select it for native bindings, device memory and runtime changes.

## Common questions

**Should a forwarding function be removed?**

Not if it preserves a public symbol, profiling hook or compilation boundary. An existing binary consumer can depend on a wrapper that looks redundant in source.

## It's working if

- You can identify the last user of each resource, even after partial setup.
- Compatibility claims name the configuration and consumer checked.

## Where it fits

Use alongside [codebase design](https://aihero.dev/skills-codebase-design). See [ask-matt](https://aihero.dev/skills-ask-matt) for other checks.
