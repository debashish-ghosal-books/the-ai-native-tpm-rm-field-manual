---
name: tpm-11-1-go-no-go
description: Checks a pipeline evidence bundle against the blocking items for the release's risk tier and drafts a GO, NO-GO or GO WITH CONDITIONS recommendation for a named person to ratify (Play 11.1 of The AI-Native Technical Program Manager's Field Manual). Use at every release candidate before the decider signs off.
---

# Go or No-Go From the Evidence Bundle (Play 11.1)

Check every blocking item in the bundle against the tier's rules and draft the three-way recommendation. A named person makes the call.

## Inputs

- The evidence bundle assembled by the pipeline: tests, evaluation results by category with counts (for AI changes), security scans, flag states tested on and off, rollback test on this release, error budget, open incidents, cost per request against limit (Play 11.2), and written sign-offs.
- The list of blocking items and thresholds for this risk tier (Play 11.11 and Appendix C).

## Steps

1. Mark each blocking item for the tier PASSED, FAILED or MISSING, quoting the value in the bundle next to its limit. A verbal sign-off counts as MISSING until it is written.
2. Check AI evaluation scores category by category, with counts, plus the fresh-question check where required (Play 11.9). Never average scores across categories.
3. Recommend NO-GO if any blocking item is FAILED or MISSING. Recommend GO WITH CONDITIONS only for non-blocking follow-ups, each with a named owner and time. Otherwise recommend GO.
4. Flag one non-blocking item in the bundle that still warrants attention, quoting the line.

## Output

The three-way recommendation on line one, the blocking-items table, any conditions with owners and times, and the watch item, followed by a blank line for the ratifying person's name and timestamp.

## Limits

- Never waive a failed or missing blocking item, and don't mention how close the launch date is.
- Store the ratified decision and the bundle together for audit (Play 10.2).
