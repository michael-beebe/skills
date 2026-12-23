## What it does

`specification-compliance` maps each applicable clause to code, an observable requirement and independent evidence. It does not infer compliance from the number of exported symbols.

## When to reach for it

Type `/specification-compliance`, or the agent can select it when implementing or reviewing a versioned standard.

## Common questions

**Does disagreement with a vendor prove a defect?**

Only the applicable contract can settle that. Two implementations may choose different permitted outcomes. The report separates vendor extensions from requirements.

## It's working if

- Each finding cites an edition, clause and applicable inputs.
- Missing evidence is marked unverified rather than passed.

## Where it fits

Use with [to-spec](https://aihero.dev/skills-to-spec) and review. See [ask-matt](https://aihero.dev/skills-ask-matt) for the workflow.
