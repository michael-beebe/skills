## What it does

`deslop` makes a patch easier to read without changing its contract. It looks for unnecessary exception handlers, deeply nested branches, redundant checks, type suppressions and comments that narrate the code.

## When to reach for it

Type `/deslop`, or the agent can use it for a cleanup request. Run it before review, against the immediate parent of the change.

## Common questions

**Will it delete every `try` block?**

No. Rethrowing the same error without any other work is different from releasing a registered buffer or translating a failure at a C interface. A handler that silently returns success may be a bug, but changing its behavior requires a separate decision.

**Why not flatten every branch?**

An early return can strand a peer waiting for a collective. Simpler local control flow must preserve the distributed protocol.

## It's working if

- The success path is readable without tracing several levels of indentation.
- Remaining handlers have a concrete purpose. Failure tests still check cleanup and error propagation.

## Where it fits

Use before [code review](https://aihero.dev/skills-code-review), or in read-only mode during review. See [ask-matt](https://aihero.dev/skills-ask-matt) for the wider workflow.
