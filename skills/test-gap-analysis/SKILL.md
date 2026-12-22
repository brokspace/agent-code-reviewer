---
name: test-gap-analysis
description: "Find the behaviour a change or module leaves untested and write the missing test cases, prioritised by risk. Use when reviewing tests, when asked whether a change is well tested, or before refactoring code with thin coverage."
---

# Test gap analysis

Coverage percentages say which lines ran, not which behaviours are checked. Work from behaviours.

## 1. List the behaviours

For the changed code (or the module under study), list each observable behaviour as a row:

| Behaviour | Inputs/conditions | Expected | Test that checks it |
|---|---|---|---|
| Rejects an expired token | token `exp` in the past | 401, no side effects | `auth.test.ts: rejects expired` |
| Accepts a token at the exact expiry second | `exp == now` | ? (decide) | none |

Include for each behaviour: the normal case, boundaries (empty, one, many, maximum, exact limits), invalid input,
failure of each dependency (timeout, error, partial result), concurrency or repetition when state is involved, and
permissions.

## 2. Map existing tests

Read the tests, do not trust their names. A test checks a behaviour only if it would fail when the behaviour breaks.
Quick check: mentally (or actually) invert the condition in the code; does a test fail?

## 3. Prioritise the gaps

Rank by (likelihood of a bug) x (cost if it ships): money, security, data loss and public contracts first; logging and
formatting last. Propose at most the top 5 to 8 cases unless asked for more.

## 4. Write the tests

- Use the project's test framework, helpers and fixture style. One behaviour per test, named after the behaviour.
- Arrange only what the behaviour needs; assert on outcomes, not on internal calls, unless the call is the contract.
- No sleeps or real network in unit tests; use the project's fakes or clocks.
- Run them. A new test for a gap must pass on correct code; when you suspect a bug, show the failing test first.

## 5. Report

The behaviour table with the gaps marked, the tests you added, the command you ran with its result, and any
behaviour you found undefined (the code's intent was unclear), as a question for the author.
