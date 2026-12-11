---
name: arena
description: Run several subagents at the same task, pick the best result as a base, and graft the strongest parts of the others into it. Use only when the user explicitly invokes `arena`, says 'arena this' or 'throw it in the arena', or when a skill the user invoked directs it. Never invoke it on your own judgment.
disable-model-invocation: false
---

# Arena

Track the phases, Frame through Verify, in a todo list if your harness has one.

## Phases

### 1. Frame

Every runner gets the same task, so the task is the contract.

1. State the artifact each runner produces and the shared grounding every runner needs, such as repo paths and docs.
2. Write the rubric: 3 to 6 concrete, gradeable criteria for success on this task. Do not show the rubric to runners.
3. Choose the starting tier, the runner count, and each runner's tier, per [Model and hardware selection](#model-and-hardware-selection).
4. Give each runner its own output location, per the `principle-separate-before-serializing-shared-state` skill. If the skill that invoked the arena sets the output locations, use those. Otherwise, use a separate git worktree per runner where you can. In Claude Code, set `isolation: "worktree"` on the Agent tool. In OpenCode, create the worktrees and give each `general` subagent its own path. If worktrees are unavailable, use `/tmp/arena-<slug>/runner-<n>/`.

### 2. Fan out

Start the runners in one message with the harness's subagent tool (OpenCode: `subagent` with `general`; Claude Code: Agent tool) so they run at the same time, unless the runner count rules say to batch them. Give each runner the task, the shared grounding, its own output location, and an instruction to produce the artifact and a short rationale that names the alternatives it considered and why it rejected them.

If a runner produces no output, continue with the others and record the dropout. If fewer than two candidates remain, re-run the dropped runners once. If still fewer than two remain, stop and report.

### 3. Judge

The judge catches your own bias. Start it after every runner finishes.

1. Use at least tier 3 when tier selection is available and permitted, on a different model from yours if one maps to tier 3 or higher. Another effort level of your own model does not count.
2. Tell the judge that it must not change any file. Use a read-only agent where available: Claude Code's `Plan`, or OpenCode's `explore`.
3. Give the judge the rubric and the candidate paths. Do not say which model produced each candidate.
4. Ask the judge to score each candidate on each rubric criterion and recommend a base.

If per-subagent model selection is unavailable or disallowed, only one model is available, or you do not know your own model, record that the different-model check did not run.

### 4. Pick a base

1. Read every candidate end to end. You can start while the judge works.
2. Score each candidate against the rubric, one criterion at a time. Do not score on overall impression.
3. Compare your scores with the judge's. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric is ambiguous. Read both rationales before you decide.
4. Among the candidates with the best rubric scores, pick the one that a future maintainer can extend most easily without breaking invariants. If two candidates tie, prefer the cleaner boundary or the smaller API, per the `principle-laziness-protocol` skill.

If every candidate fails the same rubric criterion, apply [Move up a tier](#move-up-a-tier) before you pick.

### 5. Graft

Read each other candidate again for what is worth moving into the base, usually one or two things per candidate. Rewrite each graft into the base, in the base's location, by hand, per the `principle-redesign-from-first-principles` skill, so the result follows one design. Do not paste code across.

- If the candidates converge on one shape, record the agreement and ship that shape. No graft is needed.
- If the candidates disagree on what the artifact must do, the frame was under-specified. Reframe and re-run. Do not average the candidates.

### 6. Verify

Verify the final artifact per the `principle-prove-it-works` skill. If verification finds a problem that the arena missed:

- If the frame was wrong, reframe and re-run.
- If a candidate solved it, or your graft caused it, go back to phase 5.
- Otherwise, apply [Move up a tier](#move-up-a-tier).

## Output

Deliver the final artifact and a short synthesis note that states:

- the base, and why you picked it
- the judge's verdict, and whether the different-model check ran
- each graft and the candidate it came from
- what you rejected, and why
- any convergence or dropouts
- the runner count and any batching; the tier mapping and each runner's model and effort when the harness exposes them, otherwise that tiering was unavailable; and any move up a tier with its reason
- the verification result

## Model and hardware selection

### Tiers

Set an explicit model and effort level on every subagent only when the harness supports it and its tool guidance allows it. Do not leave either to the default in that case. Otherwise, use the configured subagents and record that tiering was unavailable. Cost rises with each tier, so start low and move up only on evidence.

| Tier | Reasoning | Use for |
|------|-----------|---------|
| 1 | Light | Mechanical or generation-bound work with a tight spec, such as boilerplate, renames, or many variants of one known shape. |
| 2 | Moderate | Most well-specified implementation, config, and IaC work. |
| 3 | Deep | Work with real design choices, or several constraints that interact. |
| 4 | Deeper | Hard design, subtle correctness, or unfamiliar code where one missed invariant breaks things. |
| 5 | Deepest available | Work that failed at tier 4 for capability reasons, or long, judgment-heavy tasks. |

- Choose the starting tier from the task, not from how important the task feels. Most arenas start at tier 2 or 3.
- Run every runner at the starting tier. For judgment-sensitive work, give each runner a different design direction alongside the task.

### Map tiers to your models

1. List the models and effort levels your harness lets you assign to subagents. Rank the models from least to most capable.
2. Spread the five tiers across those options, cheapest first. A higher tier uses a more capable model, a higher effort level, or both. Do not use the highest effort level routinely. If you cannot set effort, the tiers differ only by model.
3. If you have fewer options than tiers, treat tiers that share an option as one tier. Moving up from it goes to the next different option.
4. If tiering is available, state the mapping to the user before phase 2. Do not wait for a reply.

Claude Code sets these with the Agent tool's `model` and `effort` parameters. OpenCode accepts `providerID/modelID` or `providerID/modelID#variant` on subagent runs; follow its tool guidance and set this only when the user requested a particular model or variant, otherwise use the configured agents.

### Runner count

Use three runners by default, never fewer than two, and more only to explore more design directions. Then fit the count to the hardware:

- For local models, get the number of runners that can run at once from the user or the harness config, counting yourself if you run locally. Run that many at once and batch the rest.
- If that number is one, use two runners, one after the other.

### Move up a tier

Move up only when a candidate fails for a reason that more reasoning or a stronger model would fix: it fails a rubric criterion or a verification check because it misread code, missed a stated constraint, or reasoned wrongly, or it produces incomplete or incoherent work from a clear spec.

Do not move up in these cases:

- Every candidate fails the same way. The frame is under-specified. Reframe and re-run at the same tier.
- The failure comes from the environment, such as a missing tool, access, or dependency. Fix the environment.

To move up, re-run the runners one tier higher with the same task, then go back to phase 3. Move up at most two tiers above the starting tier. If the runners are already at your highest tier, or still fail after two moves, stop and report to the user what each tier produced. If tiering is unavailable, stop and report what the available configuration produced instead of simulating a move. Reframe at most once per arena. If the reframed run also fails, stop and report.
