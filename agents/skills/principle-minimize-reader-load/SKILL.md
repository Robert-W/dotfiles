---
name: principle-minimize-reader-load
description: "Apply when reviewing or shaping code that's hard to trace. Count layers between question and answer, and hidden state in the reader's head; collapse one-caller wrappers and shrink mutable scope."
disable-model-invocation: false
---

# Minimize Reader Load

Reader load is the work a reader must do to understand code. It has two independent axes: layers to trace between the question and the answer, and hidden or mutable state to hold in their head. Guard both.

- Collapse layers that only forward: wrappers with one caller, adapters with no second implementation, pass-through methods. Inline them.
- Shrink state scope: returns over mutations, locals over fields, fields over module state, module state over globals. Derive instead of sync.
- Name an invariant once at the boundary, not in every consumer.

The test: can a new reader answer "where does X come from?" and "what can change X?" in under 30 seconds? If not, cut layers or cut state.

## With infrastructure as code

- Config layers are layers too: variable defaults, tfvars, environment overlays, Kustomize patches. Each override is a hop for the reader; keep a value set in as few places as possible.
- "What can change X" includes things outside the code: data sources, remote state, `ignore_changes`, and console drift. When the same codebase owns a value, pass it in explicitly instead of looking it up.
- Inlining a module or renaming a resource changes its address. Add `moved` blocks so the plan shows no replacements. Never trade an easier read for a destroy.
