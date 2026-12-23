---
name: systems-programming
description: Use for low-level C, C++, runtime, driver or accelerator changes involving ownership, ABI, layout, resource lifetime or critical-path abstractions.
---

# Systems programming

Start with the public contract, supported targets and repository constraints. Do not infer compatibility from a successful build on one machine.

1. Trace allocation, initialization, publication, last use and teardown. Identify the owner of each buffer, mapping, registration, queue and callback. Include in-flight operations, partial initialization and repeated teardown.
2. Check sizes **before** arithmetic, including signed strides, narrowing, alignment, padding and zero-length cases. Distinguish host, device and peer addresses. A numeric address alone does not grant access.
3. Identify exported symbols, linkage, calling conventions, structure layout and on-wire formats. Preserve intentional forwarding for C bindings, profiling and device compilation. Test an existing consumer when compatibility matters.
4. Keep policy off the critical path where possible. Compare allocation counts, synchronization, indirect calls, copies and generated code before replacing a specialized path with a shared abstraction. Do not assume templates are faster.
5. Exercise success and failure after each acquired resource. Check cleanup in reverse dependency order and verify no waiter depends on a resource already released.

Report the contract preserved, targets actually built, evidence for the affected path and any untested assumptions. If a public contract must change, stop for an explicit compatibility decision.
