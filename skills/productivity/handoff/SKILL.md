---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. By default save to the temporary directory of the user's OS (`$TMPDIR`, else `/tmp`; `%TEMP%` on Windows), not the current workspace.

For a coordinator handoff, use its approved schema and persistent destination instead. If writes are not authorized, return the content inline. Include the exact base SHA, scope, dependencies, decisions, rejected alternatives, validation evidence by platform and remaining blockers. Distinguish simulated from physical runs. Keep skill suggestions outside a strict schema unless requested. A handoff never grants access, starts workers or authorizes publication.

Start the document with the date and time you wrote it, and tell the next agent that every claim was true then but may have moved on: check any state (branches, PRs, issues) before acting on it.

For a free-form document include a "suggested skills" section, naming which skills the next agent should call the Skill tool for.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
