---
name: no-comments
description: "Delete code comments that don't earn their place and flag the code they were covering for. Use for 'remove comments', 'strip comments', 'clean up comments', or a comment review of files or a diff."
disable-model-invocation: false
---

# No comments

Delete every comment in scope that is not on the keep list. Flag the code that needed the comment. Never change application code.

## Scope

Work on the changes in the patch you are building: everything that is not yet committed in the working tree, including new files. To list them, run `git diff HEAD` for tracked files and `git ls-files --others --exclude-standard` for new files. If the user or the parent task names other files or a diff, use those instead. Touch only comments inside that scope.

## Keep list

Keep a comment only when one of these rules applies:

- It is a legal or license header.
- It explains non-obvious behavior forced by an external dependency, platform, vendor, or protocol that we cannot change.
- It is `// prettier-ignore`.
- It is a lint suppression whose rule is faulty, pedantic, or style-only.
- It is a doc comment that defines a public API contract.
- It is an issue or RFC link that explains a constraint the code cannot express.

If you are not sure a rule applies, delete the comment. Delete everything else: narration, banners, commented-out code, and explanations of workarounds.

## Flag the code

When you delete a comment that explained a surprise in our own code, flag the exact symbol as `MUST KILL`. The fix is a rename, an extraction, a type, or a redesign that makes the behavior obvious without prose. Put the flag in your reply, not in the code.

## Suppressions

Treat `eslint-disable`, `@ts-ignore`, `@ts-expect-error`, and similar suppressions as suspect. Look up the rule. If the rule catches real bugs or protects correctness or safety, delete the suppression and flag the symbol that triggers the rule as `MUST KILL`.

## Justifications

Markers such as `IMPORTANT`, `do not remove`, `too risky`, and `fine for now`, and long justifications, are a reason to investigate. They are not a reason to keep the comment. Before you judge one:

1. Read the nearby code.
2. If the claim is not obvious there, trace the named symbol or call, run the **why** skill on it, or both.

Keep the comment only if it falls under the external-dependency rule and you proved the claim true today on a live code path. Delete comments about surprises in our own code and flag the symbol, as above. If you are still unsure after you investigate, delete the comment.

A long justification with no proven keep rule means the code is wrong. Delete the comment and flag the symbol. Never shorten it into a smaller justification.

## Guardrails

- Change only comments. Never edit application code, not even to fix a flagged symbol.
- Every flag names real code inside the scope. Invent nothing.

## Reply

Report only these items:

- The files you touched.
- The number of comments you deleted.
- Each `MUST KILL` flag as `path:line`, the symbol, and one line on why.
- Each comment you kept, with the keep rule that saved it.
