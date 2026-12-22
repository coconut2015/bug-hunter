---
name: find-potential-problems
description: Use when looking for potential problems in code that has no reported bug, such as hidden failures, weak tests and objects that can reach an invalid state, when checking code against its spec, when testing code that takes a wide range of inputs such as parsers and serializers, or after a bug is found, to look for the same problem elsewhere.
---

# Find potential problems

What you find here is a suspect, not a bug. Prove each one with the `bug-hunter` skill before calling it a bug or fixing it.

Agree on the scope with the user first if it is not clear: which code, and which spec.

## Check the code against the spec

1. Find the spec: a standard, a design document, or the documented behavior of the API. If there is none, ask the user what the code should do. Do not treat the code as its own spec.
2. List the requirements in the part of the spec that is in scope, including limits, error cases and what must be rejected.
3. For each requirement, find the code that implements it and the test that covers it.
4. Report each requirement that the code contradicts, misses, or implements without a test. Quote the section of the spec.
5. Report behavior that the spec does not mention. It may be a deliberate extension, so ask instead of assuming that it is wrong.

## Test properties over many inputs

Examples only cover the cases that someone thought of. Look for a rule that must hold for every valid input, then test it with generated inputs. Common rules:

- **Round trip:** writing a value and reading it back gives an equal value.
- **Same answer:** two ways to get a result agree, such as a fast path and a slow path, or streaming and in-memory.
- **Repeatable:** doing it a second time changes nothing, such as normalizing or formatting.
- **Never crashes:** bad input gives the documented error, not a crash, a hang or a wrong result.

Then:

1. Use the property testing library that the project already has. Ask the user before adding a new one.
2. Make sure that the generated inputs include the edges: empty, very large, deeply nested, minimum and maximum numbers, unusual Unicode, duplicates, and input that is cut off.
3. When an input fails, reduce it to the smallest one that still fails, and record the seed. That input is the proving case.
4. Check that the rule itself is right according to the spec before blaming the code.

## Look for hidden failures

Find where the code handles errors: catch blocks, error callbacks, default values, fallbacks, retries, and null checks that skip work. For each one, ask:

- Is the error lost? Look for empty catch blocks, and for a null, empty or default value returned as if nothing went wrong.
- Does it catch more than it means to? Name the unrelated errors that it would also hide.
- Does a fallback hide the real problem? Check whether the spec or the documentation calls for the fallback.
- When retries run out, does the caller find out?
- Does the message say what failed, and where?
- Are resources still released when the error happens?

Follow the error to where it ends up before you report it. It may be handled upstream or downstream.

## Check for invalid states

For each important type, list what must always be true about it, such as "the end is never before the start". Then check:

- Can it be created in an invalid state?
- Can any method, or any code outside of the type, break the rule later?
- Does it hand out its internal mutable data? This may be what the spec requires, so check the spec before proposing a copy.
- Is the rule only written in a comment, with nothing enforcing it?

## Check the tests

Look at which behavior is tested, not at the coverage percentage.

- Are the error paths, the limits, and the input that must be rejected tested?
- Is concurrent or asynchronous behavior tested where it matters?
- Would the test fail if the behavior broke? Watch for tests that assert nothing useful or that only test a mock.
- Would the test break when only the implementation changes? Then it tests the wrong thing.

For each gap, name the bug that the missing test would catch. If you cannot name one, leave it out.

## Check the comments

Where a comment or document disagrees with the code, one of them is wrong. Find out which one from the spec, or ask the user.

## Look for the same problem elsewhere

Do this after a bug is proven and its root cause is known.

1. Describe the root cause as a pattern, not as the specific line. For example, "the length is read before the buffer is refilled", not "line 120 is wrong".
2. Search for the exact form first. Then widen the search one step at a time: other names, other types, sibling classes, copied code, and ports of the same code in other languages.
3. Stop widening when most of the matches are not real problems.
4. Check each match in its context. It may be handled upstream or downstream.
5. If many places share the root cause, consider whether one fix at a common place is better than many fixes. Ask the user.

## Report

For each suspect, give:

- the file and line
- what could go wrong, and the input or state that triggers it
- the evidence: the section of the spec, the failing input, or the matching pattern
- whether it is proven or still a suspect

Put the most serious first. Say what you did not check. Do not pad the list: finding nothing is a valid result.

## Credits

The "Look for hidden failures", "Check for invalid states", "Check the tests" and "Check the comments" sections are adapted from the pr-review-toolkit plugin in [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) by Anthropic (Apache License 2.0).
