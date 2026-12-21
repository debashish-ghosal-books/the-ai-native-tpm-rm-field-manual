---
name: tpm-11-7-launch-ticket-triage
description: Groups each day's launch support tickets by cause, compares with earlier days, and pulls out harm and wrong AI answers (Play 11.7 of The AI-Native Technical Program Manager's Field Manual). Use daily from launch until the exit criteria are met.
---

# Launch Ticket Triage (Play 11.7)

Give the launch owner groups to check, not conclusions. The owner reads ten tickets in each large group and confirms or corrects it.

## Inputs

- The last 24 hours of tickets about the launch, with ID, text and time.
- Causes found on earlier days.
- What was released or changed in the last 48 hours.

## Steps

1. Put any ticket about harm, money lost or someone else's data at the top, on its own.
2. Group the rest by cause: one line for the cause, the count, five ticket IDs and two quotes, and whether it's new today.
3. Compare each group's count with yesterday's, and note groups that started after a release or change.
4. List tickets that fit no group, and groups you're unsure about, with the reason.
5. List wrong AI answers to add to the evaluation set (Play 11.8).

## Output

The harm tickets, the groups, the unplaced tickets, the uncertain groups and the evaluation cases. The counts add up to the tickets given.

## Limits

- Every ticket appears once.
- Write CAUSE NOT CLEAR where the tickets don't show one. Don't merge groups because they mention the same screen.
