## What it does

`hardware-validation` checks that an operation took the claimed device path, not merely that the machine supports it.

## When to reach for it

Type `/hardware-validation`, or the agent can select it for GPU, NIC and provider qualification. A physical run requires an authorized allocation.

## Common questions

**Do NIC counters prove a GPU submitted the work?**

No. A host proxy can generate the same traffic. Pair transport counters with device queue evidence and an explicit fallback control.

## It's working if

- Each result identifies the initiator, route, direction and hardware actually exercised.
- A simulated capability failure is distinguished from a physical transfer.

## Where it fits

Use before making a hardware or performance claim. See [ask-matt](https://aihero.dev/skills-ask-matt) for the related workflows.
