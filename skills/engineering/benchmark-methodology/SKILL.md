---
name: benchmark-methodology
description: Use to design, run or review reproducible latency, bandwidth, scaling and computation-overlap experiments across implementations.
---

# Benchmark methodology

Define the comparison before collecting results. Write down what would invalidate a run and what difference would matter.

1. Pin source and benchmark revisions, compiler flags, runtime versions, placement, topology, message sizes, participant counts, synchronization, warmups and timed iterations. Reserve shared hardware before timing.
2. Match initiation, route, memory type, direction, outstanding window, completion guarantee and timer boundaries. If comparing defaults instead, label it a whole-system comparison and identify route differences.
3. Verify payloads outside the timed region and confirm the route independently. Check rank exits, retries and timeouts. Keep failures and exclusions with reasons; never convert them to zero throughput.
4. Rotate or randomize baseline and candidate order in paired runs. Preserve raw samples and run IDs. Report sample count, central tendency and spread. Do not derive request-level tails from run averages.
5. Define the numerator and denominator. Distinguish remote payload from self copies, per-peer from aggregate, and decimal from binary units. For synchronized work, report the critical participant's time where appropriate. Do not label window throughput as single-operation latency.

For overlap, measure compute alone, communication alone and combined execution with identical work. For scaling, state whether total work or work per participant is fixed. Provide the replay command, supported conclusions and limitations.
