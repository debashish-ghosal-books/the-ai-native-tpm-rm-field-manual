---
name: tpm-6-1-schedule-gap-check
description: Checks a program schedule for missing links, missing waits, unclear ends, double-booked people and durations shorter than past programs, before a scheduling tool computes the path (Play 6.1 of The AI-Native Technical Program Manager's Field Manual). Use at the start of a program and whenever the schedule changes.
---

# Schedule Gap Check (Play 6.1)

Find what's missing from the schedule. Don't compute dates, float, or the critical path. A scheduling tool does that, because a model guesses at the links.

## Inputs

- The activities: ID, name, owner, duration, what each starts after.
- The waits measured on past programs, with durations (Play 1.1).
- The weeks each person is booked, if the schedule holds them.

## Steps

1. List activities with nothing before them or nothing after them, apart from the first and the last.
2. List waits from past programs that aren't in the schedule, such as security review, evaluation run, change window, app store review, or vendor approval.
3. List activities whose end nobody could see, and suggest wording such as "review signed."
4. List links that look wrong, each as a question with the reason.
5. List people booked on two activities that could overlap.
6. Where a duration is shorter than the same wait took on past programs, list it with both numbers.
7. Propose missing activities in a separate list, each with the wait it covers.

## Output

Seven lists in the order above, each item quoting the activity IDs.

## Limits

- Don't add, remove, or reorder activities in the schedule itself.
- Quote IDs for every finding.
- For a team that releases every day, check only work that crosses teams, outside waits and dates promised to customers.
