---
name: hardware-validation
description: Use when qualifying a GPU, NIC, provider, peer mapping, DMA path or hardware-dependent fallback on an authorized allocation.
---

# Hardware validation

State the exact claim: initiator, source and destination memory, operation, peer direction, required route and completion. Capability discovery is not proof of use.

1. Confirm authorization, reservation, device visibility, process placement and timeout. Do not install drivers, change shared settings or displace another job. If resources are unavailable, report blocked.
2. Record the device, firmware, driver, SDK, provider and relevant topology without publishing private identifiers. Check both directions; local mapping, NIC registration and direct device submission are independent capabilities.
3. Run a bounded transfer with fresh nonuniform data. Check completion and visibility from the intended consumer, not just a successful return code.
4. Correlate route diagnostics with independent evidence such as port deltas, interconnect counters or device queue advancement. Isolate background traffic. A CPU proxy can generate the same NIC traffic as a GPU submitter.
5. Exercise a supported negative control, such as withholding one capability in a fixture. Verify explicit rejection or the documented fallback and cleanup. Do not disable shared hardware to inject a fault.

Report a row per tested configuration: requested path, observed path, evidence, correctness and limitations. Distinguish compiled, simulated, hardware-verified, inconclusive and unsupported results.
