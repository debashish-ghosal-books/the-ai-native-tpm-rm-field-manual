---
name: tpm-10-3-group-results
description: Compares an AI feature's results across groups of people, builds paired tests where group data isn't held, and finds patterns in the failures (Play 10.3 of The AI-Native Technical Program Manager's Field Manual). Use before launch, at each new model, and every quarter.
---

# Results by Group (Play 10.3)

Find unequal results and send them to the feature owner as defects. Don't say the feature is fair or legal.

## Inputs

- The result that matters to the customer, such as answered correctly without a call.
- The groups legal approved and the data you may use, with counts and successes per group.
- Failed cases from the lowest group, with personal data removed.
- For paired tests, 100 cases from the evaluation set.

## Steps

1. With code, compute each group's rate and divide it by the best group's. Mark groups whose rate is under 80% of the best group's. Where a group has few cases, say so, and double the sample before calling a gap of five points or more a defect.
2. Where you don't hold group data, build pairs: change only the wording, the name, or the language in each case, run both, and compare the answers.
3. Group the failed cases by what they have in common, each pattern with a count and two quotes.
4. For each pattern, name the likely cause (input handling, prompt, documents, or model) and the test that would tell.
5. Draft five cases per pattern for the evaluation set, as their own category.

## Output

The rates, the gaps, the paired-test results, the patterns with causes, and the new cases.

## Limits

- Never guess anyone's group from a name, spelling, or address.
- If you can't run code, give the formulas and leave the results blank.
