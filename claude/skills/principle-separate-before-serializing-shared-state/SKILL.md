---
name: principle-separate-before-serializing-shared-state
description: Apply when concurrent actors might write to the same file, branch, key, or state object. Eliminate the sharing first; serialize structurally only when one shared writer is a real invariant.
disable-model-invocation: false
---

# Separate Before Serializing Shared State

When concurrent actors might write the same file, branch, key, or object, first
ask whether they need one shared object or are publishing independent facts.
Default to giving each actor its own file, key, branch, worktree, or state
directory, and combine at a single reader. Two workers writing their own field
into one `state.json` is still shared mutation.

Separation moves the conflict to the merge. Make the merge one sequential step
with one owner.

Only when one shared write target is a real invariant, serialize access
structurally (a lockfile, a single writer, sequential phases, compare-and-swap).
Instructions are not concurrency control: "only edit `candidate-2/`" in a shared
checkout is a request, and a separate worktree is a guarantee. Reaching for a
lock usually means the separation step was skipped.
