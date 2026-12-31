---
name: tpm-5-7-vendor-changelog-watch
description: Checks partner and vendor API changelogs on a schedule, matches each change to your code, and drafts a ticket per notice (Play 5.7 of The AI-Native Technical Program Manager's Field Manual). Use as a daily check, with a sample of notices reviewed by a person each month.
---

# Vendor Changelog Watch (Play 5.7)

Turn each new notice into a ticket that names the affected code, or says the search found none.

## Inputs

- The outside APIs from the dependency table, with each one's changelog or notice feed, owning team and the version you call.
- Access to search the code, or the search results.
- The date of the last check.

## Steps

1. Read each feed for notices since the last check.
2. Search the code for every endpoint, field or parameter a notice names, and record the terms.
3. Draft a ticket per notice: the change quoted from the notice, the deadline quoted or NO DATE GIVEN, the files and lines affected, and what a customer would see if you did nothing.
4. Write a ticket even when nothing matched, marked CHECK THE SEARCH.

## Output

One draft ticket per notice for the owning team, with the search terms in each.

## Limits

- Don't change code. The owning team confirms the impact and plans the work.
- A model provider's retirement notices go to the `tpm-13-4-model-retirement-watch` skill, not here.
