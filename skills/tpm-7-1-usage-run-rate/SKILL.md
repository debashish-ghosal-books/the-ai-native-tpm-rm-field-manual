---
name: tpm-7-1-usage-run-rate
description: Forecasts this month's AI and cloud usage bill from the recent daily rate and checks it against the alert levels (Play 7.1 of The AI-Native Technical Program Manager's Field Manual). Use weekly, or daily when usage is close to an alert level.
---

# Usage Run Rate (Play 7.1)

Say where the usage bill will land and which alert it reaches, early enough to act.

## Inputs

- Daily usage spend for the month so far, by feature or agent.
- The monthly usage budget and the agreed alert levels, such as 50%, 80% and 100%.
- Events that affected usage, such as a launch or a model change.

## Steps

1. With code or a spreadsheet formula, take spend to date and add the daily rate of the last 14 days for each day left. If you can't run code, give the formulas and leave the results blank.
2. Compare spend to date and the forecast with each alert level, and name the levels reached.
3. Find the features or agents that moved the rate most, and match them to events where one fits.
4. Draft the action the team agreed for each level reached: look for the cause at 50%, move routine calls to a smaller model at 80%, and ask the sponsor or apply a cap at 100%.

## Output

The forecast, the alert levels reached, the biggest movers, and the drafted actions.

## Limits

- If no event explains a change, write "cause not known yet."
- One person releases the reserve. This skill only reports.
