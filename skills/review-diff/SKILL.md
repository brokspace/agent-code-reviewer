---
name: review-diff
description: "Review a diff, branch or pull request for real defects and report them with file, line, evidence, severity and a suggested fix. Use when asked to review changes, a PR, a commit range or the working tree."
---

# Review a diff

## 1. Get the change

- Working tree: `git diff` and `git diff --staged`. Branch: `git diff <base>...HEAD` (three dots: changes since the
  merge base). Pull request: `gh pr diff <number>` and `gh pr view <number>` for the description.
- Note the base branch, the size (files, lines) and the stated intent. If the intent is missing, infer it from the
  diff and say that you did.

## 2. Read in this order

1. Tests and public interfaces (what the author claims the change does).
2. The core logic change.
3. Call sites of every changed function, including ones outside the diff (`git grep <name>`).
4. Configuration, migrations, dependency and CI changes (these are easy to skim past and costly to get wrong).

## 3. Check each suspicion

For each possible problem, write the triggering condition ("when `items` is empty", "when two requests race").
Confirm by reading the code path, or by running a test or a short script. Unconfirmed: mark as **question**.

## 4. Report

Start with a one-line verdict: **request changes**, **approve with comments** or **approve**. Then the findings, most
severe first:

```text
[blocker] src/billing/invoice.ts:88 - total is computed before discounts are applied
  When: an invoice has a percentage discount and a fixed fee.
  Why it matters: customers are overcharged; the test fixture has no fee so the test passes.
  Fix: apply discounts in computeLines() before summing (see line 61), add a fixture with both.
```

End with: what you checked (files read, tests run), what you did not check, and at most three optional suggestions.

## Severity guide

| Severity | Use for |
|---|---|
| blocker | Wrong results, security hole, data loss, broken build or contract, failing tests |
| major | Likely bug under realistic conditions, missing test for the main change, risky migration |
| minor | Clarity, naming, small duplication; author may ignore |
| question | You cannot tell whether it is a bug; ask with the condition you worry about |
