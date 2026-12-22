---
name: write-good-tests
description: Use when writing, changing or reviewing tests, including the unit test for a bug fix. Write enough negative tests to capture the behavior, cover the edge cases, and make sure that each test can catch a real bug.
---

# Write good tests

## Negative tests

Oftentimes, negative tests are not being generated enough to capture the behavior. A test that good input works says nothing about what happens to bad input.

For each behavior, list what must be rejected, what must fail, and what must not happen. Take the list from the spec, not from the code: a check that is missing from the code can only be found this way. If the spec does not say what should happen, ask the user.

Cover the kinds that apply:

- **Invalid input:** missing, empty, null, wrong type, malformed, cut off, extra data at the end.
- **Just past the limit:** test the last value that is allowed and the first one that is not, as a pair.
- **Wrong state or order:** used before it is ready, after it is closed, or twice.
- **Failure of something it depends on:** an error, a timeout, or a partial result.
- **Not allowed:** missing permission, or an option that is turned off.
- **Must not happen:** no write, no event, no change to the input, no second call.

For each negative test:

- Make only one thing wrong. Correct that one thing and the input must be accepted. Otherwise the test may pass for the wrong reason.
- Check for the specific error, and for its details that callers rely on, such as the position in the input. "It throws something" is not enough.
- Check what is left behind: state unchanged, no partial output, resources released.

Also test unusual input that is valid and must be accepted. Otherwise code that rejects too much passes every negative test.

Before finishing, compare the negative tests with the list. Say which items have no test, and why.

## Edge cases

In testing, be sure to cover edge cases. Consider these depending on the things being tested:

- **Values:** the range for values, and possibly the min / max of the data type.
- **Arrays of inputs:** generate 0, 1, 2, 3, and a random number of inputs, including a large one.
- **Order:** some algorithms may have issues with monotonic increasing, monotonic decreasing, reverse ordering, or somewhat random order.

The large one may take too long to run all the time, but at least run it during verification.

When a test uses random input, record the seed so that a failure can be repeated.

## Make each test able to catch a bug

- Before writing a test, name the mistake in the code that would make it fail. If you cannot name one, redesign the test.
- Work out the expected value by hand or from the spec. Never compute it with the code being tested.
- Do not write a test that fails only when someone makes a deliberate change, such as one that checks the value of a constant. Test the behavior that depends on it.
- Test real behavior. Mock only what is slow or external, and give the mock the complete structure of the real data.
- When finished, imagine realistic mistakes in the code: a wrong branch, a wrong limit, a missing check, an empty return. At least one test should fail for each. If none does, add the test.

## More than one version of the same code

When the same code exists in several languages or versions, run the same test cases, including the negative ones, against each and compare the results. A difference is a suspect: the spec decides which one is right.

## Credits

The "Make each test able to catch a bug" section is adapted from [superpowers](https://github.com/obra/superpowers) by Jesse Vincent (MIT License).
