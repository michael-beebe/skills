---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Identify how to verify each requirement. Prefer existing public interfaces. Add internal protocol, integration and hardware checks where they catch distinct failures.

Use the approved test plan or confirm the proposed seams with the user. In unattended work, flag missing decisions instead of assuming approval.

3. Write the spec using the template below. Publish only when authorized; otherwise return the draft. Do not mark a parent spec ready for automation unless explicitly requested.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## Requirements

For standards-based work, replace the user stories below with a requirements table. Call the Skill tool with "specification-compliance" when available. Pin the edition, cite clauses, identify permitted inputs, participants, memory domains, completion, ordering, errors and independent acceptance checks. Keep extensions and performance objectives separate.

For product work, use user stories:

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Prefer stable symbols. For systems work, include revision-pinned source and test paths when they locate a contract or regression.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- The observable behavior or protocol invariant each test verifies and the configurations it covers
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
