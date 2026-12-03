---
name: principle-prove-it-works
description: Apply after completing a task, before declaring done. Verify against the real artifact (run the feature, read the actual value, inspect the diff), not a proxy, self-report, or 'it compiles.'
disable-model-invocation: false
---

# Prove It Works

Verify every output by checking the real thing directly: run the feature, read
the actual value, inspect the diff. Proxies (file mtimes, self-reports, cached
output, "it compiles") do not count. When a check fails, suspect the observation
method before the system.

Script the check when you can. A deterministic script that reruns the comparison
beats a one-time look. Keep its output where the human can see it, and commit it
only when the trail must be auditable later.

## With infrastructure as code

Format and validate prove the code parses, not that it does what you meant. Get
as close to the real artifact as the environment allows. Run every check that is
available. If a tool or access is missing, skip that check, run the next one,
and say what you skipped. Any check is better than none.

In order of strength:

- `tofu fmt -check`, then `tofu init -backend=false` and `tofu validate`.
- Linters and static analysis, if installed: `tflint`, `trivy config`, `checkov`.
- `tofu test`, if the module has tests.
- Rendered output, for generated config: run `kustomize build` or
  `helm template` and read the result, not the overlay source. Validate it with
  `kubeconform` if installed.
- A plan, if you can run one. Each create, update, replace, and destroy must
  trace to an intended change.

When done, list the checks you ran, the checks you skipped and why, and what
only a plan or apply can prove, such as a resource that may be replaced.
