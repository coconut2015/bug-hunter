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

## Check a copy fix

When proposing a fix that makes a copy, double check if copy is necessary against the spec.

The original function may be correct that returns the original instance.

Make copy at the right place.

When in doubt, ask user.

## Self-review

Always do a self-review for any code changes.

Certainly, if there are other models available, check with user if they have other models such as Neon and GPT-6.1 Sol. Check with user if they have other models, and by default pick the best balance of depth and cost model.

If possible, I want a different model to review the code written by a model.
