---
name: tpm-16-6-on-call-load
description: Reviews three months of pages for on-call load, noisy alerts and pages tied to agent changes (Play 16.6 of The AI-Native Technical Program Manager's Field Manual). Use monthly, as release volume grows.
---

# On-Call Load (Play 16.6)

Show where night pages come from and which changes would remove the most of them.

## Inputs

- Pages for the last three months: time, service, alert, action taken, the change that caused it, and its author type.
- The rotation and working hours.
- Your limit for night pages per shift.

## Steps

1. With code, count pages per shift and those outside working hours, by month. Group by the date a shift starts, with the time of day removed.
2. List alerts that led to no action, by name and count.
3. List pages tied to agent changes, and the hour those changes deployed.
4. Find groups of alerts that always arrive within five minutes of each other. Compare the times themselves, not rounded ones.
5. Name the three changes that would remove the most night pages, with how many each would have removed, such as holding agent changes for top-tier services outside working hours.
6. List shifts over the night-page limit, without naming people.

## Output

The load table, the noisy alerts, the agent-change pages, the alert groups and the top three fixes.

## Limits

- Use only the log. If you can't run code, give the formulas and leave the results blank.
- Deleting an alert needs the service owner's agreement. Say who to ask.
