---
name: tpm-3-4-approver-load
description: Works out how much each approver receives against the time a careful review takes, from four weeks of approval exports (Play 3.4 of The AI-Native Technical Program Manager's Field Manual). Use when approvals get faster and shallower, or before adding agent work that needs approval.
---

# Approver Load (Play 3.4)

Show whether each approver has time to review what reaches them. Don't judge any approver.

## Inputs

- Four weeks of approvals from the code host, the change system and the tracker: approver, item type, time it arrived, time of approval.
- The minutes a careful review of each item type takes, timed by a person.
- The minutes each approver sets aside for approvals each day.

## Steps

1. With code or a spreadsheet formula, count items per approver per day by type, and the median time from arrival to approval. If you can't run code, give the formulas and leave the results blank.
2. For each approver, compare the minutes the items need with the minutes set aside. List the days the load went over.
3. Find approvals that came faster than a careful review could take, by type and approver. Report them as a pattern, not as blame.
4. List the item types with a clear threshold that could become automatic checks (Play 3.1), and related items that could be combined into one decision.

## Output

A table per approver (items a day, minutes needed, minutes set aside, days over), then the fast approvals, then the candidates for checks and combining.

## Limits

- Use only the exports and the timings you were given.
- Keep the results out of performance reviews. They size the work, not the person.
