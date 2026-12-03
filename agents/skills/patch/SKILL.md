---
name: patch
description: Generate an ordered series of patch files, one atomic commit each. Use only when the user runs /patch or explicitly asks for patches.
disable-model-invocation: false
---

# Patch

**You own the design. Plan, review, verify. Delegate implementation. Stay in the lead**

1. `architect` for the shape.
2. Delegate code writing to a sub-agent with a specific scope (file paths,
   design with minimal changes per `principle-laziness-protocol` and
   `principle-minimize-reader-load`).
3. Run each patch through `deslop-code`, then verify it per
   `principle-prove-it-works` before committing.

## Delivery

Order the patches so each builds on the last and a reviewer can follow the sequence.

- One commit per patch. Each commit **MUST** have a single intent. One logical
  change such as a specific bug fix, feature addition, or refactor. No mixing of
  unrelated updates.
- Use Conventional Commits (`feat:`, `fix:`, `chore:`, ...), subject under 80
  characters.
- Each patch applies on top of the previous ones and passes its checks before
  you start the next: build and tests, or `tofu fmt -check` and `tofu validate`
  for IaC.
- For IaC, judge the plan for the whole change, not per patch. If it needs more
  than one apply (for example, cutting over before removing the old resource, or
  moving resources between state files), group the patches into stages whose
  plans are each safe to apply on their own.

## Output

Before delegating, clone the project into scratch; `<base>` is its `HEAD`.
Sub-agents write only in the clone. If the project has uncommitted changes, ask
whether they matter before cloning.

When done, write the patches to `/tmp/patches`, even if the harness has its own
scratch directory. `<feature>` is a short kebab-case summary of the change.

```bash
mkdir -p /tmp/patches
outdir=$(mktemp -d /tmp/patches/<repo>-<feature>.XXXX)
git format-patch --filename-max-length=40 <base>..HEAD -o "$outdir"
```

**Reply** with `$outdir`, `<base>`, one `<file name>: <subject>` line per patch
in order with stage boundaries marked, and `git diff --stat <base>..HEAD`.
