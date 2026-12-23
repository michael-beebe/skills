---
name: production-readiness
description: Use for release readiness, production hardening or deciding whether a workaround, fallback or experimental implementation can safely ship.
---

# Production readiness

Define the release scope and supported configurations. Inspect the actual candidate revision, not just a PR description. Do not publish, merge or change infrastructure as part of an assessment.

| Check | Evidence to request |
|---|---|
| Contract | Supported features, compatibility and explicit behavior when a capability is missing |
| Lifecycle | Partial initialization, repeated use, teardown with outstanding work and bounded failure handling |
| Recovery | Safe retry boundary, cleanup, coherent fallback and a tested rollback path |
| Operations | Actionable diagnostics, resource limits, redacted evidence and deployment instructions |
| Performance | Representative workloads, regressions, resource costs and limits of available measurements |

For each workaround, identify the triggering condition, underlying cause, affected versions and test that proves it is needed. Remove obsolete paths only after checking supported targets. Retain necessary fallbacks with explicit capability checks and failure tests. Never replace a correctness guarantee with a faster heuristic.

Separate release blockers from follow-ups. For each blocker give a location, impact, smallest corrective action and acceptance check. Mark unsupported or unverified configurations explicitly. A clean review is not release authorization.
