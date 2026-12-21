---
name: tpm-14-11-deprecation-tracker
description: Tracks a retiring API version's usage per customer each week, drafts outreach for the largest users, and reports against the retirement date (Play 14.11 of The AI-Native Technical Program Manager's Field Manual). Use weekly from the deprecation notice until the version is retired.
---

# Deprecation Tracker (Play 14.11)

Run the retirement like a program, with who still uses the old version each week.

## Inputs

- Weekly calls per customer for each version, from gateway logs.
- The published end date and the usage level agreed for retirement.
- The account teams for each customer.
- The migration guide and the open migration changes in your own SDKs and sample code.

## Steps

1. With code, compute each customer's calls on the old version this week and the change from last week.
2. List the largest remaining users first, with their account team, and flag those whose use hasn't fallen.
3. Draft a short note for each account team with the customer's numbers and the end date.
4. Check that the retiring version returns the Deprecation and Sunset headers, and list your own SDKs and samples not yet moved.
5. Report against the end date: total use, customers left, and whether use is below the agreed level.

## Output

The weekly table, the outreach notes and a status line for the program report.

## Limits

- The product owner signs the retirement in writing.
- If you can't run code, give the formulas and leave the results blank.
