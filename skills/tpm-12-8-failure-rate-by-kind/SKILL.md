---
name: tpm-12-8-failure-rate-by-kind
description: Computes change failure rate and recovery time by author type and kind of change over 13 weeks, and says which differences the counts support (Play 12.8 of The AI-Native Technical Program Manager's Field Manual). Use monthly, and before tightening any group's gates.
---

# Failure Rate by Kind (Play 12.8)

Show whether more releases bring more incidents, and for which kinds of change.

## Inputs

- Changes in the last 13 weeks and the 13 before: ID, date, author type and kind.
- Incidents and rollbacks, with the change that caused each.

## Steps

1. With code, compute per group the changes, failures, rate and median recovery time, for both periods.
2. Say which differences the counts can support, using at least 100 changes and 10 failures per group.
3. For smaller groups, list each failure with its cause instead of a rate.
4. Put release volume next to the number of incidents for both periods.
5. Report incidents with no change linked, as a share of the total.

## Output

The group table, the supported differences, the failure lists for small groups, and the volume trend.

## Limits

- Don't call a rate better or worse when the counts are too small.
- Don't explain a rise with a cause that isn't in the data. If you can't run code, give the formulas and leave the results blank.
