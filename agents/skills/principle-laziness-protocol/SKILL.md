---
name: principle-laziness-protocol
description: "Apply when refactoring, evaluating diff size, or tempted to add abstractions or layers. Bias toward the smallest change that solves the problem."
disable-model-invocation: false
---

# Laziness Protocol

- **Consolidate decisions.** Do not repeat the same choice in several places. Put it behind one source of truth and pass the result as a simple flag.
- **Minimize the diff.** Make the smallest change that solves the problem. Fewer lines beat "elegant" boilerplate.

## With infrastructure as code

- Judge the size of a change by the plan (replaces, destroys, address changes), not by lines of code.
- Consolidate within one environment, not across environments, unless all environments are meant to change together.
- **Never** delete a resource to make the code smaller.
