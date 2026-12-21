---
name: tpm-8-3-merge-queue-failures
description: Works out why merge queue batches failed from the queue log, separates changes that broke alone from pairs that broke together and flaky tests, and reports queue waits by author type (Play 8.3 of The AI-Native Technical Program Manager's Field Manual). Use every week on repositories that merge through a queue.
---

# Merge Queue Failures (Play 8.3)

Show why batches failed and how long changes waited, from the queue log alone. The platform team changes the setup.

## Inputs

- A week of the queue log: batch ID, changes in the batch, author type of each change, result, time entered, time merged.
- Failing job names and error lines per batch.

## Steps

1. With code or a spreadsheet formula, count batches run and batches failed, and compute the failure rate. If you can't run code, give the formulas and leave the results blank.
2. For each failed batch, name the change that broke it if the log shows it, or write NOT KNOWN.
3. List failures caused by two changes that each passed alone.
4. List failures from a test that also passed on the same code, as likely flaky.
5. Compute the median and longest wait in the queue, by author type.
6. Compare with the book's rule: more than about one batch in five failing points to smaller batches. Almost no failures with a growing wait points to larger batches or more runner capacity (Play 8.8).

## Output

The counts and rates, the failed batches with their cause, the pairs, the flaky tests, the waits, and up to three changes to the setup that the data supports, or "no change supported."

## Limits

- Don't name a cause the log doesn't show.
- Show every number with the counts behind it.
- Check that hotfixes used their priority lane and that no agent change jumped the queue, and report any that did.
