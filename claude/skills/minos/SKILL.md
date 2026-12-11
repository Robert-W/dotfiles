---
name: minos
description: Use for /minos, 'judge this plan', 'is this a good plan', 'evaluate this proposal', or 'assess this design'. Judges a plan, design, RFC, or proposal against its goals and returns a verdict. Use interrogate to break code.
disable-model-invocation: false
---

# Minos

Judge a proposal and return a verdict. Do not rewrite the proposal.

## Frame

The proposal is what the user names: a file, a link, or text in the prompt.
State its goal with the **in-your-own-words** skill. Ask the user when the goal
is unclear. Read the code, config, and docs the proposal touches before you
judge it.

## Judge

Judge each criterion on its own, not on overall impression:

- **Goals**: a step delivers each stated goal.
- **Order**: each step comes after the steps it depends on.
- **Risk**: each irreversible step, data loss, downtime, or security exposure
  has a rollback path or a reason it has none.
- **Simplicity**: no simpler approach meets the same goals, per the
  `principle-laziness-protocol` skill.
- **Scope**: the proposal has every step the goals need and no step they don't.

Cite the step and the evidence for each finding: a file, a doc, or the
proposal's own text. Mark what you inferred.

## Assumptions

List the facts about the current system that the verdict depends on. Offer to
verify them with the **interrogate** skill, with the assumptions as the scope
and the goal as the intent. If the user accepts, revise the verdict for each
assumption that fails.

## Output

- **Goal**: the restatement.
- **Verdict**: approve, revise, or reject, and the findings that decided it.
- **Risks**: each risk finding, before the others.
- **Findings**: for each criterion, its findings with their evidence, or "none".
- **Assumptions**: the list, and the interrogate result if it ran.
