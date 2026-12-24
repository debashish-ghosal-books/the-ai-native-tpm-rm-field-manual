---
name: tpm-8-4-test-trace
description: Traces tests to acceptance criteria and finds criteria no test really checks (Play 8.4 of The AI-Native Technical Program Manager's Field Manual). Use before a build moves toward release, especially when AI wrote some of the tests.
---

# Test Trace (Play 8.4)

Build a criterion-to-test table that a reviewer can check line by line. Don't write new tests.

## Inputs

- The acceptance criteria, numbered.
- The test code.
- The latest test results.

## Steps

1. For each criterion, find the tests that exercise it and quote the exact assertion.
2. Give each match a verdict:
   - CHECKS IT: the assertion would fail if the criterion weren't met.
   - WEAK: a wrong answer would still pass, as when the test checks only that the answer isn't empty.
   - NONE: no test.
3. List tests that trace to no criterion, and tests that assert a value different from the criterion.
4. If the code and a criterion disagree, report it. Don't assume the code is right.

## Output

A table with criterion, test, quoted assertion and verdict, then the gaps by criterion. Omit the coverage figure, since it doesn't show whether any test checks a criterion.

## Limits

- Judge a test by its assertion, never by its name. A test that mentions the feature isn't a match until its assertion checks the criterion.
- The table counts toward verification only after a person reads each quoted assertion.
