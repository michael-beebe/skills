---
name: concurrency
description: Use for shared-memory races, memory ordering, atomics, lock-free algorithms, GPU synchronization, contention and progress guarantees within a process or device.
---

# Concurrency

Name the thread, lane, group, device or host that owns each access. Identify the governing language and platform memory models; do not transfer a CPU guarantee to DMA or device memory without evidence.

1. Write the smallest conflicting execution as ordered events per participant. Mark the stored value, publication event, observation and dependent access.
2. Identify the required happens-before edges. For each edge, cite the actual lock, atomic ordering and scope, barrier participation rule or documented platform guarantee. Distinguish atomicity from visibility.
3. Check lifetime separately: reuse after wraparound, cancellation, ABA, reclamation and outstanding callbacks. Identify the linearization point for operations claiming linearizability.
4. Draw the wait dependencies. Check lock order, starvation, bounded queues, oversubscription and whether the thread needed for progress can run. Never fix a race with a delay.
5. Exercise the adverse schedule using an existing scheduler, test fixture or synchronization hook. Add a stress run if available. State which accesses a sanitizer can observe and which it cannot.

Return the forbidden outcome, the mechanism excluding it, and a regression that distinguishes the two. A passing stress run alone does not establish correctness.
