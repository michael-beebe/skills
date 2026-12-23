---
name: distributed-correctness
description: Use for multi-process communication, collectives, remote completion, deadlocks, distributed state machines, fault injection and progress across nodes.
---

# Distributed correctness

Pin the protocol version, participants, ranks, endpoints, routes and progress model. Follow the repository's protocol-specific guidance for the actual guarantees.

1. Trace a single operation from issue through local buffer reuse, transport completion, remote placement and consumer visibility. Mark which events the API actually promises. A local send completion is not automatically remote visibility.
2. Trace a second operation that changes the schedule: another peer, context, route, epoch or delayed reply. Verify that an old completion cannot satisfy a new request.
3. For a collective, check membership, call order, empty contributions and simultaneous participants. Trace one rank failing setup while others succeed. No rank may wait for a message the protocol will never send.
4. Test asymmetric progress and exhausted credits with a bounded launcher. Capture rank-specific progress and exit status. Avoid extra barriers that accidentally establish the ordering under test.
5. Distinguish rejection before submission from uncertain completion after submission. Require proof of safe replay before retrying a non-idempotent operation or changing route.

Use a legal event schedule or a deterministic simulator to isolate a failure. Repeat on the real provider when the result depends on its guarantees. Report missing ranks, timeouts and lost diagnostics separately from successful rejection.
