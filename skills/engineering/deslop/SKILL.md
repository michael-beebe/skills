---
name: deslop
description: Use for code cleanup, simplifying AI-generated patches, excessive try/except or try/catch blocks, deep nesting, redundant guards and unnecessary abstractions. Preserve behavior and review scope.
---

# Deslop

Make the normal path easy to read and the failure path honest. Match the surrounding code, not a generic style guide. Start with the requested diff or files. For a stacked PR use the immediate parent, not the whole stack. In review mode report findings only; never edit or commit on behalf of a reviewer.

## Inspect the failure path first

For each handler, name the operation that can fail, the expected failure, and what this layer can do about it.

- Remove catch-and-rethrow wrappers that add nothing. Avoid logging the same failure at every layer.
- Catch only where this layer can recover, translate an error at a contract boundary, or add otherwise unavailable context. Keep the protected region as small as the recovery policy allows. Preserve the original cause and stack.
- Prefer existing scope-based cleanup, context managers, RAII or `defer` to repeated cleanup branches. Do not move releases before the last use or change lock scope accidentally.
- Flag blanket catches, silent success, invented defaults and speculative retries. Changing a swallowed error into a raised error is a **behavior change**, not automatic cleanup. Isolate it as a bug fix with its own regression.
- Preserve intentional boundaries: exceptions must not escape a C ABI, a task supervisor may need to record failures, and one rank returning early can strand its peers. Never retry a possibly completed operation just to simplify the handler.

## Flatten the normal path

1. Trace success from input to result. At three nested decisions, look for an exit or a named operation; this is a review cue, not a depth limit.
2. Prefer guard clauses for independent rejection cases, `continue` for skipped elements and no `else` after an unconditional exit. Preserve evaluation order, side effects, cleanup and collective participation.
3. Keep related decisions together. Extract a helper only when its name explains a real operation. Do not replace indentation with callbacks, nested ternaries, clever boolean expressions or a chain of trivial helpers.
4. Remove redundant validation of already-established invariants, dead branches, unused options, speculative extensibility, obvious comments and duplicate conversions. Keep checks at trust boundaries and checks required by the contract.
5. Flag casts, blanket type suppressions and warning disables that conceal an unchecked assumption. Fix the underlying type or establish the invariant. Preserve necessary ABI conversions and documented compiler workarounds.

For example, when `None` means no work and callers already handle decoding errors:

```python
# Before
def receive(packet):
    try:
        if packet is not None:
            if packet.ready:
                return decode(packet.payload)
        return None
    except DecodeError:
        raise

# After
def receive(packet):
    if packet is None or not packet.ready:
        return None
    return decode(packet.payload)
```

## Verify equivalence

Compare return values, error types and propagation, diagnostics, resource lifetime, synchronization and observable side effects. Exercise success, each changed exit and a failure inside the former protected region. If execution is unavailable, name the missing checks. Do not claim equivalence on line count alone.

In review mode, cite the location, unnecessary complexity and smallest safe rewrite. Separate real defects from preferences. If the code is already direct, leave it alone.
