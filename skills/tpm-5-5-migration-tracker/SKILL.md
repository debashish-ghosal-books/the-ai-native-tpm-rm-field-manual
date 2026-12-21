---
name: tpm-5-5-migration-tracker
description: Sorts repositories for a platform migration or library upgrade, then tracks each one to merged, blocked or needing a person (Play 5.5 of The AI-Native Technical Program Manager's Field Manual). Use at the start of a migration, then weekly until the old version is retired.
---

# Migration Tracker (Play 5.5)

Keep one current list of where the migration stands in every repository.

## Inputs

- The migration guide.
- Every repository that uses the old version, from dependency data, with owner and last deployment.
- Each repository's migration change and its status, after the first week.

## Steps

1. Place each repository: MECHANICAL (only steps the guide describes; name them), NEEDS A PERSON (uses something the guide doesn't cover; quote the code), NOT USED (no deployment in 180 days; ask the owner first) or CAN'T TELL.
2. Treat a repository with no tests as NEEDS A PERSON, and say why.
3. Suggest an order: one low-risk repository first, then the ones others depend on.
4. Each week, mark each repository merged, change open, blocked (with the reason) or needs a person, and list changes waiting more than a week for review.
5. List repositories that will miss the support end date at the current pace.

## Output

The sorted list in week one, then each week the status table and the repositories at risk.

## Limits

- No effort estimates.
- Repositories that miss the date go to Play 5.4's escalation rule, with their owners named.
