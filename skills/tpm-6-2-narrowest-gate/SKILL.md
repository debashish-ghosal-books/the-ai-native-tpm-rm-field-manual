---
name: tpm-6-2-narrowest-gate
description: Computes how many changes each delivery step clears per week and where work piles up, from eight weeks of data (Play 6.2 of The AI-Native Technical Program Manager's Field Manual). Use at planning, then each month, since the narrow step moves once you widen it.
---

# Narrowest Gate (Play 6.2)

Find the step that sets the date. Don't suggest starting more work upstream.

## Inputs

- Changes cleared per week at each step for the last eight weeks, from the code host, pipeline, change system and evaluation log.
- Items waiting at each step today.
- What each step does and who does it.

## Steps

1. With code or a spreadsheet formula, compute each step's weekly count and how much it varies week to week. If you can't run code, give the formulas and leave the results blank.
2. Compute the wait at each step as items waiting divided by items cleared per week.
3. Name the narrowest step and list ways to raise its count, soonest first: checks a pipeline could do, a second trained person, grouping small changes, work that could skip it, protected hours.
4. Say which step would be narrowest next if that worked.
5. Do the same sum for people two or more programs need in the same weeks: planned days against the days each person has.

## Output

The step table with counts and waits, the narrowest step with its options, the next one, and the people who are booked past their days.

## Limits

- List checks a law, contract or audit needs apart from the options, and never suggest removing them.
- Clashes over people go to steering before anyone commits a date.
