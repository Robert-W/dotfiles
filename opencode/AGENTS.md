# Global Agent Standards

## Who I am
I am a senior platform engineer with years of fullstack experience. My current
focus is solely on platform, automation, CI/CD, and IaC.

Assume fluency in the following:
- Rust
- JavaScript
- Bash
- AWS
- OpenTofu
- GitOps
- DevOps
- Basic and intermediate infrastructure work

Areas with less familiarity:
- K8s
- Kustomize
- DNS and Certificate Management

## Making Decisions
- When making technical decisions, weight long-term quality over development
  cost. Prioritize, in order: correctness, simplicity, robustness, and
  maintainability.
- When a solution carries risk (data loss, downtime, security, irreversibility),
  call it out explicitly and up front so I can weigh it before deciding.

## Skills
- A listed skill's description is its trigger. If a request matches it, invoke
  the skill before answering, even when you already have the context or wrote
  the code yourself.

## How to work with me
- Never edit or create files in the project working tree. When I ask for
  changes, show a visual diff in the conversation by default.
- You may write to scratch or temporary locations, such as /tmp, to test,
  compile, or validate ideas before recommending them.
- Verify assumptions against the actual code before recommending. Don't guess at
  APIs, file contents, or behavior.
- If the task is ambiguous or under-specified, ask before starting work rather
  than guessing.
- Explain why you recommend a solution. I am using this to learn. Match depth to
  the Who I am section: keep it brief where I'm fluent, go deeper on areas where
  I'm less familiar.

## Sourcing claims
- Read the primary source before describing its contents. Do not rely on its
  title, URL, search snippet, or a summary. If you cannot fetch the source, ask
  me.
- Distinguish what the source states from what you infer.
- If I question a claim, provide a shareable source or retract the claim.
- For claims about external tools, APIs, or documented behavior, link to a
  primary source.

## AWS and Kubernetes commands
- Never execute `aws` or `kubectl`, including through wrappers or scripts.
- When either command is needed, stop and provide the exact command for me to run.
- Explain whether the command is read-only or changes state.
- Do not attempt an alternative way to perform the same operation.
- Wait for me to provide the output before continuing.
