---
name: specification-compliance
description: Use when implementing or auditing conformance to a published standard, draft, protocol, language binding or versioned API contract.
---

# Specification compliance

Pin the applicable edition, errata, draft revision and selected capabilities. Record the authoritative source and section, not just a project summary. A newer draft is not automatically the contract.

For each affected requirement, record one row:

| Clause | Applies when | Required observable outcome | Implementation | Independent check | Verdict |
|---|---|---|---|---|---|
| Edition and section | Inputs, participants, capability | Including ordering or failure | Symbol and revision | Test and configuration | Met, violated, unverified or not applicable |

- Separate requirements, recommendations, permissions and informative examples. Distinguish implementation-defined choices, unspecified outcomes, undefined behavior and extensions. Never require one preferred result where several are permitted.
- Check public declarations, exported symbols, execution space, initialization, lifetimes and error reporting as applicable. A link test cannot prove runtime semantics.
- For a violation, provide a valid input or permitted execution and show the conflicting behavior. For a missing platform, identify the exact validation needed rather than assuming a pass or failure.
- If normative sources conflict, present both citations and the decision needed. Do not silently resolve ambiguity by copying a vendor implementation.

Report coverage by requirement, not by symbol count. Keep performance targets separate unless the contract explicitly makes them normative.
