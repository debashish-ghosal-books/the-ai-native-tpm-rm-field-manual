---
name: tpm-12-1-stage-check
description: Compares a rollout stage with the live version on errors and AI quality signals, and recommends move on, stay or stop (Play 12.1 of The AI-Native Technical Program Manager's Field Manual). Use at the end of each rollout stage for every release to customers. A person decides.
---

# Stage Check (Play 12.1)

Say whether the stage may move on, with the deciding measure.

## Inputs

- The stage rules and limits for the release's tier.
- Measures for the new and the live version over the same hours, with counts: errors, speed, bad ratings, refusals, guardrail triggers, answer length, cost and a sampled evaluation score.
- Bad-answer reports from staff and users.

## Steps

1. Build a table: measure, live, new, limit, and inside or outside.
2. Check that the stage has run long enough and has enough conversations. If not, recommend STAY.
3. List measures that moved a lot and are still inside their limits.
4. Group the reports by theme, with counts.
5. Recommend MOVE ON, STAY or STOP with the deciding measure.

## Output

The table, the time and volume check, the movers, the report themes and the recommendation.

## Limits

- One measure outside its limit means STOP, even if the rest improved.
- A person makes the call, unless the tier's rules let the rollout tool stop on its own.
