---
name: tpm-6-4-milestone-signals
description: Checks the leading signals of a slipping milestone each morning and drafts an alert to the owner when one crosses its limit (Play 6.4 of The AI-Native Technical Program Manager's Field Manual). Use every morning, from saved tracker queries.
---

# Milestone Signals (Play 6.4)

Tell the milestone owner a signal moved, with the items behind it. Don't predict a slip.

## Inputs

- The milestone, its date and owner.
- Each signal's limit and its value each week for six weeks, from the tracker queries.
- The items behind each signal.
- The alerts sent in the last five days.

## Steps

1. Find the signals that crossed their limits today.
2. For each, draft an alert of at most six lines: the signal, the limit and today's value, when it started to move (the week and its value from the list), the three items that add most to it with links, and the question: expected, watching or a risk?
3. Say if the same signal fired in the last five days.
4. Count how often each signal fired with nothing behind it, from the owners' replies, and list any that reached five.

## Output

The alerts, then the signals to drop or reset.

## Limits

- Give a cause only when an item states it.
- A reply of "risk" goes into the risk log with a trigger and an owner (Play 6.5).
