---
name: tpm-6-9-forecast-scoring
description: Logs every forecast as it's made, adds the actual date, and scores each forecasting source on how often the real date landed in its range (Play 6.9 of The AI-Native Technical Program Manager's Field Manual). Use at every forecast to log it, and each quarter to score.
---

# Forecast Scoring (Play 6.9)

Show which forecasters to trust and how much to widen their ranges.

## Inputs

- The forecast log: date made, item, low and high dates, stated odds, source and actual date.
- The deployment log, for actual dates.
- A row for the plain rule "as long as the last one took."

## Steps

1. Add each new forecast to the log, and fill in actual dates from the deployment log.
2. For each source with ten or more finished forecasts, compute with code the share inside the range, the average range width in days and the average miss in days.
3. Compare stated odds with the share that landed inside, say whether misses were mostly early or late, and work out how much wider the ranges would have to be to match the stated odds.
4. Compare each source with the plain rule.

## Output

One short paragraph per source, then the sources with fewer than ten finished forecasts, which get no verdict.

## Limits

- Sources are tools, methods or roles. Replace any person's name with the role.
- Never rank people. Each person sees their own score in private.
