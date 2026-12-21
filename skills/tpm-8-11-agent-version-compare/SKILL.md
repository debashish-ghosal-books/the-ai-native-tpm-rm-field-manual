---
name: tpm-8-11-agent-version-compare
description: Compares a new coding agent version, model or shared instruction file with the current one from a pilot, measure by measure with the counts behind each, and recommends widen, hold or go back (Play 8.11 of The AI-Native Technical Program Manager's Field Manual). Use at the end of each agent pilot.
---

# Agent Version Compare (Play 8.11)

Show whether the new version is as good as the current one or better on the measures agreed before the pilot. The platform lead decides.

## Inputs

- Per merged change, for each version: version, repository, size, retries, review rounds, sent back or not, failure or rollback, and cost per task.
- The limits agreed before the pilot.

## Steps

1. With code or a spreadsheet formula, compute each measure for both versions with the counts behind it: change failure rate and rework (Play 12.8), retries per merged change (Play 8.7), review findings and cost per task. If you can't run code, give the formulas and leave the results blank.
2. Mark each measure inside or outside its limit.
3. Name the measures with too few events to compare, and how many more changes you'd need. A difference based on fewer than ten events is "too few to compare."
4. Say whether the two versions worked on similar changes, by size and repository.
5. Quote up to three review comments that are new with the new version.
6. Where measures move in opposite directions, say so, and name the one the program said matters most, if it did.

## Output

A table (measure, current, new, counts, limit, inside or outside), the findings above, and a recommendation of widen, hold, or go back, with the reason in one sentence.

## Limits

- Don't average over a measure that's outside its limit.
- A pilot usually needs a few dozen merged agent changes before the numbers say much. If it has fewer, recommend hold.
