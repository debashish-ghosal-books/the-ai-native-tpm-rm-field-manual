---
name: tpm-6-3-forecast-simulation
description: Writes and runs a simulation that forecasts a finish week from recent throughput and scope growth (Play 6.3 of The AI-Native Technical Program Manager's Field Manual). Use every week, before anyone gives a date, once there are at least six weeks of data since the team's AI tools last changed.
---

# Forecast Simulation (Play 6.3)

Produce a 50% and an 85% finish week from a script a person can rerun. Never report a number the script didn't print.

## Inputs

- Items finished in each week since the AI tools last changed.
- Items remaining, and new items added each week.
- The kinds of work, if different people do them, such as agent changes, integration work and work that waits on evaluations.

## Steps

1. Write a plain script with the inputs at the top, a fixed random seed and 10,000 runs. Each run picks a past week at random, subtracts its count, adds the usual scope growth, and repeats until nothing is left.
2. Add a hand-checkable test: if every past week is 5 and 20 items remain with no new items, every run takes 4 weeks. Run it first.
3. Run the script for each kind of work, and take the latest date across them.
4. Print the 50% and 85% weeks, the simple average answer for comparison, and the inputs used.
5. With fewer than six weeks of data, use older weeks and mark the forecast LOW CONFIDENCE.

## Output

The script, the test result, and the printed forecast for each kind of work. Commit the script to the team's repository.

## Limits

- If you can't run code here, give the script and leave the results blank.
- The team confirms the range before anyone else sees it.
