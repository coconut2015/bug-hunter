---
name: bug-hunter
description: Use when hunting for bugs, analyzing or fixing a bug, or making any code changes. Prove that it is a bug, analyze the root cause, check whether a fix that makes a copy is necessary, and self-review the changes.
---

# Bug hunter

## Prove the bug

When hunting for bugs, always come up with a case to prove that it is a bug.

Sometimes, an error is handled elsewhere or handled in a flow upstream or downstream. So, it is not necessarily a bug. There is an equivalence in handling.

Thus, you need to prove that it is a bug.

The case that proves that it is a bug needs to be used as the unit test for the solution later provided.

## Root cause

For each bug found, please analyze the root cause.

I do not want solutions that are superficial that only fix the symptom rather than the root cause.

State the root cause explicitly, with the chain from cause to symptom, before proposing a fix.

If only a symptom fix is possible, say so and ask the user.

### Find the root cause

Do these before proposing any fix:

1. Read the complete error message, warnings and stack trace.
2. Reproduce it reliably. If you cannot, gather more data instead of guessing.
3. Check what changed: recent commits, dependencies, configuration, environment.
4. If several components are involved, log what enters and leaves each one to find where it breaks, then investigate that component.
5. Trace the bad value backward, caller by caller, to where it originated. Fix it there, not where the error appears.
6. Find similar code that works, and list every difference from the broken code.

### Test the theory

- State one hypothesis: what the root cause is, and why you think so.
- Test it with the smallest possible change, one variable at a time.
- If it is wrong, undo the change and form a new hypothesis. Do not stack fixes.
- If you do not understand something, say so.

## Fix

- Run the proving case before the fix and see it fail for the expected reason. Run it again after the fix and see it pass.
- Make one fix for the root cause. Do not bundle in refactoring or other improvements.
- Run the other tests too. Do not say that the bug is fixed without having seen the results.
- If three fixes have failed, stop. The design itself may be wrong, so discuss it with the user before trying another.
- For a flaky test, wait for the actual condition, with a timeout, instead of sleeping for a guessed time.

## Check a copy fix

When proposing a fix that makes a copy, double check if copy is necessary against the spec.

The original function may be correct that returns the original instance.

Make copy at the right place.

When in doubt, ask user.

## Self-review

Always do a self-review for any code changes.

Certainly, if there are other models available, check with user if they have other models such as Neon and GPT-6.1 Sol. Check with user if they have other models, and by default pick the best balance of depth and cost model.

If possible, I want a different model to review the code written by a model.

### How to review

- Tell the reviewer what the change is meant to do, and give it the complete diff.
- Check the change against the rules of the project, such as AGENTS.md or CLAUDE.md. Quote the rule when one is broken.
- Check each finding separately before acting on it, preferably with a reviewer that did not report it. Drop the ones that do not hold up.
- Leave out personal preference, and anything that the compiler or linter already reports.
- Report problems that were there before the change separately. Do not fix them in the same change.

## Credits

The "Find the root cause", "Test the theory" and "Fix" sections are adapted from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT License).

The "How to review" section is adapted from the code-review and pr-review-toolkit plugins in [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) by Anthropic (Apache License 2.0).
