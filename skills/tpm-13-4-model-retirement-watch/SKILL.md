---
name: tpm-13-4-model-retirement-watch
description: Checks configuration for unpinned model names, watches providers for retirement notices, and plans the move backward from the end date (Play 13.4 of The AI-Native Technical Program Manager's Field Manual). Use monthly, and on the day a provider's notice arrives.
---

# Model Retirement Watch (Play 13.4)

Make sure no feature learns of a model's retirement too late to move.

## Inputs

- Every AI configuration file.
- The dependency table's model rows, with retirement dates or promised notice periods (Play 5.7).
- The provider's model and deprecation pages, or a pasted notice.
- The features that use each model, with owner, evaluation scores, customer notice period, and holidays, freezes and release dates.
- The working days each step of a move takes, and who decides on a freeze exception and on using the fallback.

## Steps

1. List model names in configuration that aren't pinned to a dated or numbered version.
2. Read each provider's page, compare it with the dependency table, and list new dates, changed dates and new successors, quoting the page and the day you read it.
3. For a model with an end date, quote the last day it works and count the working days left, leaving out freezes.
4. Plan each feature's move backward from that day: rollout, customer notice with results, fixing what the shadow run finds and rerunning the gate, shadow run, prompt changes, first evaluation on the successor.
5. List spare days per feature, smallest first, and features the fallback could serve while the move finishes, with what they'd lose.

## Output

Unpinned names, provider changes, and for each retiring model the plan, the spare days and the decision needed this week.

## Limits

- If a step's length, a notice period or the person who decides isn't given, write ASK. Don't suggest one.
- If spare days are negative, say so in the first line.
- Don't assume the successor works with today's prompt. Run the evaluation set on it.
