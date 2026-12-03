---
name: principle-redesign-from-first-principles
description: Apply when a new requirement changes the model of an existing design, not when it fits as a small change. Design the target as if the requirement were there from the start, then deliver it incrementally.
disable-model-invocation: false
---

# Redesign from first principles

When integrating a change, don't bolt it onto the existing design. Redesign as if the requirement had been a foundational assumption from the start.

- Read all affected files and understand the current design.
- Ask: "if we were writing this from scratch with this new requirement, what would we build?"
- Propagate the change through every reference: types, docs, examples, rationale sections.
- Think about the whole redesign, then deliver it incrementally.

## With infrastructure as code

- Design the target from scratch; migrate to it without recreating stateful resources. Use `moved`, `import`, and `removed` blocks instead of destroy-and-recreate.
- "Every reference" includes variables, outputs, every environment's tfvars or overlay, CI pipelines, and policies.
- Judge the plan for the whole change, not per increment. Increments are for review; they are applied together.
- If the migration needs more than one apply, design it as ordered stages. For example: create the new resource and cut over to it before removing the old one, or move resources between state files. Each stage's plan must be safe to apply on its own.
