---
name: patch
description: Generate an ordered series of patch files, one atomic commit each. Use only when the user invokes the `patch` skill or explicitly asks for patches.
disable-model-invocation: false
---

# Patch

**You own the design. Plan, review, verify. Delegate implementation. Stay in the lead.**

1. Clone the project into scratch. `<base>` is the clone's `HEAD`, and `<repo>`
   is the project directory's name. If the project has uncommitted changes, ask
   whether they matter before cloning. Sub-agents write only in the clone.
2. `architect` for the shape. Its output is the ordered list of patches, each
   with one intent, grouped into stages for IaC, per [Delivery](#delivery). If
   two shapes for a patch trade off in ways a rubric can grade and neither is
   clearly better, leave that patch's shape open and record both shapes.
3. For each patch in order:
    1. Delegate code writing to a write-capable sub-agent (OpenCode: `subagent`
       with `general`; Claude Code: Agent tool). Give it the clone's absolute
       path, the file paths, the design with minimal changes per
       `principle-laziness-protocol` and `principle-minimize-reader-load`. Tell
       it to leave the changes uncommitted. If step 2 left the patch's shape
       open, delegate it through `arena` instead, per [Arena](#arena).
    2. Wait for the implementation sub-agent, then invoke `deslop-code` on the
       uncommitted diff. After that, invoke `principle-prove-it-works` and
       verify it.
    3. Commit it in the clone, per [Delivery](#delivery), before starting the
       next patch.

## Arena

Use `arena` for a patch only when two or more designs each satisfy the patch's
intent and the rubric can grade their tradeoffs. Use one sub-agent for
mechanical patches and for patches whose shape `architect` already fixed. Most
patches in a series do not need an arena.

- Run the arena on one patch, not the series. Frame it with the patch's intent,
  the shape decisions `architect` fixed, the open shapes, and the commits
  before it.
- Give each runner a worktree of the clone at its `HEAD`:
  `git -C <clone> worktree add -b arena-<n>-<k> <scratch>/arena-<n>/runner-<k>`.
  Do not use harness-provided automatic worktree isolation, which branches from
  the session's repository, not the clone. Each runner commits its candidate on
  its branch.
- After you pick a base, apply its commit to the clone without committing:
  `git -C <clone> cherry-pick --no-commit <commit>`. Graft by hand there. Then
  remove the runner worktrees and branches.
- Step 3.2 is the arena's Verify phase. Run all of it on the uncommitted change
  in the clone. In step 3.3, write the commit message yourself, do not reuse the
  runner's.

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

When done, write the patches to `/tmp/patches`, even if the harness has its own
scratch directory. `<feature>` is a short kebab-case summary of the change.

```bash
mkdir -p /tmp/patches
outdir=$(mktemp -d /tmp/patches/<repo>-<feature>.XXXX)
git format-patch --filename-max-length=40 <base>..HEAD -o "$outdir"
```

**Reply** with `$outdir`, `<base>` and the branch it came from, one
`<file name>: <subject>` line per patch in order with stage boundaries marked,
and `git diff --stat <base>..HEAD`. For each patch that went through `arena`,
add its synthesis note.
