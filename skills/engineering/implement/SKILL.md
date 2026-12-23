---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use an approved task snapshot if supplied. Otherwise fetch the ticket and its spec and state the title. Ask about ambiguity interactively; when unattended, report a blocker instead of expanding scope.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run focused checks during development. Before review, call the Skill tool with "deslop" when available on the current patch only. Revalidate changed paths. Follow project requirements for compiler, ABI, runtime and hardware coverage. Distinguish a host build, simulation and real device results.

In a managed run, return the patch, checks performed, missing evidence and blockers to the coordinator. Do not run commands, spawn reviewers, commit or publish outside your assigned permissions. Stop here.

Otherwise call the Skill tool with "code-review" on the changes since the agreed base. Fix findings and rerun affected checks. Commit only if authorized, on the agreed branch.
