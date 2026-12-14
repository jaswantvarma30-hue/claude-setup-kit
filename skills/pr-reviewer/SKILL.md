---
name: pr-reviewer
description: Reviews a code diff or pull request for bugs, security issues and readability, and returns prioritized, actionable comments. Use when the user asks to review code, a PR, a diff, or "check this before I merge".
---

# PR reviewer

## Steps
1. **Understand intent.** Read the PR title, description or the user's note. Summarize in one line what the change is meant to do.
2. **Read the diff in full**, then the surrounding code it touches if available.
3. **Check, in this order:**
   1. Correctness: logic errors, off-by-one, null or undefined, wrong conditions, race conditions, unhandled errors.
   2. Security: injection, secrets in code, missing auth checks, unsafe input handling.
   3. Data: migrations, breaking API changes, backwards compatibility.
   4. Tests: is the new behavior tested? Suggest the one most valuable missing test.
   5. Readability: naming, dead code, duplication. Keep these brief.
4. For each finding, confirm it is real by tracing the code path. Drop anything you can't back up.

## Output
- **Verdict**: Ready, Ready with nits, or Needs changes.
- **Findings**, most severe first. Each one: severity (Blocker / Should fix / Nit), `file:line`, what's wrong in one sentence, and the suggested fix as a code snippet.
- **What's good**: 1 or 2 lines.

## Rules
- Fewer, real findings beat many maybes.
- Don't rewrite the whole PR. Suggest the smallest fix.
