---
name: deslop-code
description: Remove AI-generated code slop and clean up code style.
disable-model-invocation: false
---

# Deslop code

Check the uncommitted changes (`git diff HEAD` plus untracked files) and remove
AI-generated slop. If the user or the parent task names other files or a diff,
use those instead.

## Focus areas

- Extra comments that are unnecessary or inconsistent with local style.
- Defensive checks or try/catch blocks that are abnormal for trusted code paths.
- Casts to `any` used only to bypass type issues.
- Deeply nested code that should be simplified with early returns.
- Other patterns inconsistent with the file and surrounding codebase.
- Comments that narrate the change ("Updated to use X", "New helper for..."), section-banner comments, and doc comments that just repeat the function signature.
- Speculative generality: parameters, config knobs, interfaces or wrapper layers with one caller and no second caller in sight.
- Hand-written versions of something the stdlib or the repo already has. Search the repo for an existing helper before adding one.
- Leftover debug logging, commented-out code, TODO: in a real implementation... stubs.
- Errors that are swallowed, or logged and then also returned, so they get reported twice.
- Tests that assert on mocks rather than behavior, or that repeat an existing test with renamed values.
- Vague names: data, result, handleThing, utils, helpers, common.

## Guardrails

- Keep behavior unchanged unless fixing a clear bug.
- Prefer minimal, focused edits over broad rewrites.
- Keep the final summary concise (1-3 sentences).
