---
name: tpm-11-10-release-calendar
description: Merges the web and API, client app, AI configuration and quarterly system release schedules into one four-week calendar, and finds clashes, AI configuration releases with no evaluation run before them, customer notice deadlines and cross-cadence dependencies (Play 11.10 of The AI-Native Technical Program Manager's Field Manual). Use each month.
---

# Release Calendar (Play 11.10)

Put every cadence on one calendar so product and support can see when behavior changes. The release manager resolves the clashes.

## Inputs

- The web, SaaS, and API release rules.
- The branch cut, submission, and rollout dates of each client app train.
- The AI configuration releases planned, with their evaluation runs.
- Quarterly or vendor system releases.
- Business events, customer notice periods and days with thin on-call cover.

## Steps

1. Build a table by day for the next four weeks, one column per kind of release.
2. List days when two changes reach the same customer screen.
3. List AI configuration releases with no evaluation run before them (Play 13.2).
4. List customer notices that must go out, with the last date to send each (Play 11.15).
5. List releases that depend on a slower cadence, such as a quarterly core system, with the gap in days (Play 14.9).
6. List releases planned on days with thin on-call cover or during a business event.

## Output

The calendar table, then the five lists.

## Limits

- Use only the dates given. Mark missing ones DATE NEEDED.
- Don't move any release. Propose moves as questions to the owners.
