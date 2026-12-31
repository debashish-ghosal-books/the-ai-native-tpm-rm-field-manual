---
name: tpm-5-3-dependency-triggers
description: Checks every dependency contract against the escalation triggers each morning and drafts a short message for each one that trips (Play 5.3 of The AI-Native Technical Program Manager's Field Manual). Use every morning, once saved filters have been right for a month.
---

# Dependency Triggers (Play 5.3)

Find the dependencies that need a conversation today, while there's still slack. Don't send anything.

## Inputs

- The dependency contracts with today's slack, from the tracker fields (Play 5.2).
- The links from each dependency to the programs and milestones behind it.
- Today's date, and the triggers your team set.

## Steps

1. Check four triggers: slack under five working days with the provider's work not started, or under two working days in any state; no date confirmation in 14 days; the provider's date past the needed-by date; a committed date passed without delivery.
2. For each that trips, give the trigger, the dependency ID, both dates, the slack and the cost per week from the contract.
3. List the programs and milestones behind it.
4. Draft a message of at most six lines, with one question and a reply-by time. Low slack goes to the provider's engineering manager, and asks for a start date or the fallback. No confirmation goes to the provider's named owner, and asks for a yes or a new date. A date past the needed-by date goes to both engineering managers, and asks which date moves. A missed committed date goes to the leader both teams share, and asks for the fallback today and who pays for the delay. When the needed-by or missed-date trigger trips, skip the low-slack message. Where the contract doesn't name that person, write NAME NEEDED.
5. Compare with yesterday's run, and mark triggers that tripped before and got no answer.

## Output

One block per tripped trigger, with repeats from earlier days first.

## Limits

- Write COST MISSING when the cost field is empty, and draft a message to the product owner too.
- State facts, with no blame and no words like urgent. The TPM talks to the providing team before anything goes to managers.
