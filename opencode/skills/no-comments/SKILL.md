---
name: no-comments
description: Delete comments that don't earn their place and flag code for refactor or caller review. Use for 'remove comments', 'strip comments', 'clean up comments', or as a comment-cleanup pass in a larger workflow.
---

# No comments

Delete comments that do not earn their place. Keep anything a tool might read.
Flag code for refactor and comments for caller review. Do not change code.

## Scope

A caller may name a repository or clone, files, or a diff. Use those. Otherwise
use the current repository and its uncommitted patch:

- `git -C <repo> diff HEAD` for tracked files.
- `git -C <repo> ls-files --others --exclude-standard` for new files.

Touch only comments in scope. Skip generated and vendored files. If a file has
a generated marker such as `DO NOT EDIT`, skip it.

## Delete

Delete a comment only when it is clearly one of these:

- It narrates what the code does.
- It is a banner, change summary, or commented-out code.
- It restates a symbol name or signature.

Do not delete a comment because it is long, emphatic, or marked `IMPORTANT`.
Investigate those under [Justifications](#justifications).

## Keep

Keep these without a flag:

- Legal and license headers.
- Issue or RFC links that state a constraint the code cannot express.
- Explanations of non-obvious behavior forced by an external dependency,
  platform, vendor, or protocol that we cannot change.
- Public API doc comments that define a contract.

## Review instead of deleting

For a comment that is not on the keep list, leave it in place and add a `REVIEW`
flag when any of these applies:

- A tool might read it. This includes build, lint, format, codegen, bundler,
  coverage, and documentation tools.
- It is a shebang, generated marker, or doc comment with type metadata or a code block.
- It suppresses or configures a check, whether in a comment or an attribute.
- It uses directive-like syntax.
- It is not clearly prose or commented-out code.

Do not edit attributes or other non-comment code. Report them for the caller to review.

## Justifications

Markers such as `IMPORTANT`, `do not remove`, `too risky`, and `fine for now`
trigger investigation, not preservation.

1. Read the nearby code and trace the named symbol or call. Run `why` if it is
   available and the history is not clear.
2. Keep the comment only under the external-dependency rule and only when the
   claim is true on a live path today.
3. Otherwise delete it and flag the symbol `REFACTOR`. For a long justification
   with no keep rule, delete and flag. Never shorten it.
4. If a tool might read it, leave it and add `REVIEW` instead.

## Flags

- `REFACTOR`: a deleted comment explained a surprise in our code. Name
  `path:line`, the symbol, why, and a suggested fix: rename, extraction, type, or redesign.
- `REVIEW`: a comment stayed because a tool might read it or it suppresses a
  check. Name `path:line`, the symbol or tool, and why deletion needs review.

Every flag names real code in scope. Do not write flags into the code and do not
fix flagged code yourself. A caller may delegate that work.

## Verification

Do not run project checks. The caller owns verification. Report that checks were not run.

## Guardrails

- Change only comments.
- Never touch generated or vendored files.
- Invent nothing. Every flag names real code in scope.

## Reply

Report:

- Files touched.
- Number of comments deleted.
- Each `REFACTOR` flag as `path:line`, symbol, reason, and suggested fix.
- Each `REVIEW` flag as `path:line`, symbol or tool, and why it needs review.
- Kept comments that were not flagged, with the keep rule.
- Checks: not run. The caller owns verification.