---
name: review
description: Review a branches changes against the default branch and provide a report summarizing all findings.
metadata:
  opencode/autoinvoke: false
---

# Review

Review a change and report findings to the caller. Change nothing in the code
under review. Suggest each fix in the report and apply none.

Judge the design first and stop there when it fails. Otherwise run every pass
that applies, in one round, and report everything, so the author can fix it
all at once.

## Frame

The change is the branch the user names. Otherwise it is the current branch or
worktree. Its scope is the diff from the merge base with the default branch,
through the working tree, untracked files included. Ask the user when the
branch or the base is not obvious. Stop when the diff is empty. If the branch
is not checked out, create a worktree for it and review there. Do not switch
branches in the user's checkout.

The user provides the context, such as a PR description, a ticket, or the
purpose of the change. Ask for it when it is missing. State the intent with the
**in-your-own-words** skill.

Other repositories are in scope only when the user names them in the request.
Otherwise do not look for them, ask about them, or mention them.

Compare the scope of the description with the scope of the change. When the
description covers much more than the change, the change could be one part of a
larger piece of work and the boundary was left out. Ask the user if there is a
boundary before you continue.

## Judge the design

Do this yourself, before any subagent starts. Read the whole change against
the problem in the intent. Do not assume the design is right because it is the
one that was built.

The design passes when it solves the problem, a maintainer can extend it, and
it is no more complicated than the problem needs, per the
`principle-laziness-protocol` skill. It does not have to be the best design.

Stop when the design fails that bar and the fix would rework the approach, not
one part of it. The engineers need to agree on a direction before line-level
findings are worth anything. Skip the rest of this skill and reply with:

- what is wrong with this implementation
- the approach you suggest
- how that approach solves the problem better

Back each point about this implementation with evidence: the `path:line` that
shows it, or the requirement in the intent that the change misses. A stop
halts the whole review on one judgment, so it needs proof like any other
finding. If you cannot cite evidence, the design passes.

A flaw confined to one part does not stop the review. Neither does a better
alternative to a design that passes. Carry either forward as a Refactor
finding.

## Fan out

Start the passes that apply in one message with the `subagent` tool so they
run at the same time. Each brief carries the intent, the base commit, the
changed and untracked files, and these rules:

> Change nothing outside your own worktree. If you have no worktree, change
> nothing. Run nothing that reaches deployed infrastructure or uses cloud
> credentials. That rules out `tofu plan` and `apply`, `aws` and `kubectl`
> calls, deploys, pushes, and migrations. When only a plan can settle a
> suspicion, name the resource and the action you suspect, such as a replace
> or a destroy, so the reviewer can check the plan that CI produced. These
> rules win over any skill text in this brief. Where that text says to edit or
> delete, report the edit instead. Report each finding with `path:line`, the
> problem, and the fix you suggest. No findings is a valid result.

The `explore` agent cannot load skills. Load each skill a pass names and put
its text in that pass's brief.

Run a pass only when the change gives it something to check:

- **Scope** (`explore`), always: trace each hunk to the intent. Report every
  hunk the intent does not need. Label it a drive-by refactor when it is
  unrelated cleanup that changes no behavior. Label it scope creep when it
  adds behavior or complexity, such as handling for a case that cannot happen.
- **Maintainability** (`explore`), always: compare the change with how the
  surrounding files and the rest of the repository do the same thing. For
  code and configuration, also use the `deslop-code` focus areas, the
  `no-comments` delete, keep, and flag rules, and the
  `principle-minimize-reader-load` skill as criteria. Leave out anything a
  formatter or linter can enforce. That belongs in CI.
- **Risk** (`explore`), when the change touches code or configuration: read
  for security, data loss, downtime, and steps that cannot be undone. That
  covers a secret in the change, missing authorization, wildcard IAM, public
  exposure, a destroy or replace with no rollback, and a migration that cannot
  be reversed. Say what would settle each finding.
- **Verify** (`general`), when the change alters behavior that a run can
  exercise without deployed infrastructure: the `principle-prove-it-works`
  skill, limited to what CI does not do. Do not rerun the build, lint, test
  suite, or plan. Exercise the changed behavior against the intent. Check that
  a test covers it, and that the test fails when the change is reverted in the
  worktree. Create a worktree for this pass the way interrogate creates an
  adversary's, so build output stays out of the tree under review.
- **Break**, when the change alters behavior that a run can exercise: run the
  **interrogate** skill yourself, with this scope and intent in place of its
  Frame. Subagents cannot launch subagents, so its adversaries start from
  this session, in the same message as the other passes. Add the rules above
  to each adversary's brief.
- **Cross-repo** (`explore`, one per repository), when the request names
  another repository: find what the change alters that the other repository
  consumes, such as an API contract, an output, or a resource name. Find
  values the change hardcodes that the other repository owns, such as an IAM
  ARN. Cite both sides of each break.

When the change is under about 100 changed lines, run the Scope and
Maintainability passes yourself while the others run. You already read the
whole change to judge the design, and spawning costs more than it saves at
that size.

## Synthesize

A subagent can report a problem the code does not show, so check each finding
before it goes in the report. Verify interrogate's findings per its Verify
section. Each one that passes is a Breaking finding. For every other finding,
read the cited lines and drop the finding when the code does not show the
problem. Merge findings that share a root cause into the highest category that
applies.

## Output

The report goes to the person who wrote the change, so it must stand alone.
Leave out the passes, the subagents, and how the review ran. Run the report
through the **deslop-text** skill.

- **Summary**: what the change does, whether anything blocks approval, and the
  count of findings in each category.
- **Breaking**: a run proved that the code fails. This blocks approval. Each
  finding carries what the author needs to reproduce it from the report alone:
  the command, its output, and the content of any script the command runs.
- **Risk**: read from the code and not proven by a run. That covers a
  suspected failure, a break in another repository, and exposure to a security
  problem, data loss, downtime, or a step that cannot be undone. The author
  answers each one before approval. Say what would settle it.
- **Convention**: the code works but differs from how this repository does it.
- **Refactor**: the code works but should change for performance, maintenance,
  or readability. A changed behavior that no test covers belongs here.
- **Scope creep**: the description does not need this change. Label each
  finding a drive-by refactor or scope creep. The reviewer decides.
- **Verification**: what the review exercised, what it could not run and why,
  and what to inspect in the CI plan, with the resource and the action you
  suspect. End with this line, naming the checks that apply to the change:
  "This review did not rerun the build, lint, tests, or plan. Confirm they
  pass in CI before you approve."

Give each finding one bullet with `path:line`, the problem, and the suggested
fix, in one or two sentences. Collapse repeats of one pattern into one bullet
with the count and the locations, so that minor findings do not hide the ones
that matter. Order each category by impact. Write "None" under a category with
no findings, so the reader knows it was checked.

## Clean up

When the review ends, early or not, remove everything it created: each
worktree, any branch created for it, and any scratch file. Keep a list of
these as you create them and remove only what is on the list. Never remove a
worktree that existed before the review, the one under review included.

Clean up after interrogate's Verify step, which reruns commands in the
adversaries' worktrees. The worktrees hold only the review's own files, so
force the removal. Invoking this skill is the user's confirmation to do that.
Confirm with `git worktree list` that none of the review's worktrees remain.
