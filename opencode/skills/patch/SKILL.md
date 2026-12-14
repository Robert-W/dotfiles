---
name: patch
description: Generate an ordered series of patch files, one atomic commit each. Use only when the user invokes the `patch` skill or explicitly asks for patches.
---

# Patch

**You own the design. Plan, review, verify. Delegate implementation. Stay in the lead.**

1. Clone the project into scratch. `<base>` is the clone's `HEAD`, and `<repo>`
   is the project directory's name. If the project has uncommitted changes, ask
   whether they matter before cloning. Subagents write only in the clone.
2. `architect` for the shape. Its output is the ordered list of patches, each
   with one intent, grouped into stages for IaC, per [Delivery](#delivery). If
   two shapes for a patch trade off in ways a rubric can grade and neither is
   clearly better, leave that patch's shape open and record both shapes.
3. For each patch in order:
    1. Delegate code writing to a write-capable `general` subagent. Give it the
       clone's absolute path, the file paths, and the design with minimal changes
       per `principle-laziness-protocol` and `principle-minimize-reader-load`.
       Tell it to leave the changes uncommitted. If step 2 left the patch's shape
       open, delegate it through `arena` instead, per [Arena](#arena).
    2. Invoke `no-comments` on the uncommitted diff in the clone. Resolve
       its `REFACTOR` and `REVIEW` flags per [No-comments](#no-comments).
    3. Invoke `deslop-code` on the final diff. Then invoke
       `principle-prove-it-works` and verify it.
    4. Commit it in the clone, per [Delivery](#delivery), before starting the
       next patch.

## No-comments

- `REFACTOR`: delegate the smallest fix that preserves the patch's intent to a
  write-capable `general` subagent in the clone. Rerun `no-comments` after the
  fix. Do not commit while `REFACTOR` flags remain.
- `REVIEW`: decide whether the comment is safe to remove. Remove it only when
  the code and project config show it is safe, and run the relevant checks.
  Record in the final reply why any reviewed comment remains. Do not commit
  with unreviewed `REVIEW` flags.

If a refactor cannot preserve the patch's intent, revise the affected patch or
split the refactor into a prerequisite patch, then reassess downstream patches.
Ask the user only when the redesign changes requirements, public behavior, or a
tradeoff they must decide.

## Arena

Use `arena` for a patch only when two or more designs each satisfy the patch's
intent and the rubric can grade their tradeoffs. Use one subagent for
mechanical patches and for patches whose shape `architect` already fixed. Most
patches in a series do not need an arena.

- Run the arena on one patch, not the series. Frame it with the patch's intent,
  the shape decisions `architect` fixed, the open shapes, and the commits
  before it.
- Give each runner a worktree of the clone at its `HEAD`:
  `git -C <clone> worktree add -b arena-<n>-<k> <scratch>/arena-<n>/runner-<k>`.
  Do not use `worktree_create` here. It uses the session's repository, not the
  clone. Each runner commits its candidate on its branch.
- After you pick a base, apply its commit to the clone without committing:
  `git -C <clone> cherry-pick --no-commit <commit>`. Graft by hand there. Then
  remove the runner worktrees and branches.
- Steps 3.2 and 3.3 are the arena's Verify phase. Run both on the uncommitted
  change in the clone. In step 3.4, write the commit message yourself, do not
  reuse the runner's.

## Delivery

Order the patches so each builds on the last and a reviewer can follow the sequence.

- One commit per patch. Each commit **MUST** have a single intent. One logical
  change such as a specific bug fix, feature addition, or refactor. No mixing of
  unrelated updates.
- Use Conventional Commits (`feat:`, `fix:`, `chore:`, ...), subject under 80
  characters.
- For IaC, judge the plan for the whole change, not per patch. If the change
  needs more than one apply, group the patches into stages whose plans are each
  safe to apply on their own.

## Output

When done, write the patches under `/tmp/patches/<repo>/<feature>/`, even if
OpenCode has its own scratch directory. `<repo>` is the project directory's
name. `<feature>` is a short kebab-case summary of the change. Create the parent
directories before `mktemp` creates the unique output directory.

```bash
mkdir -p /tmp/patches/<repo>/<feature>
outdir=$(mktemp -d /tmp/patches/<repo>/<feature>/XXXX)
git format-patch --filename-max-length=40 <base>..HEAD -o "$outdir"
```

**Reply** with `$outdir`, `<base>` and the branch it came from, one
`<file name>: <subject>` line per patch in order with stage boundaries marked,
and `git diff --stat <base>..HEAD`. For each patch that went through `arena`,
add its synthesis note.
