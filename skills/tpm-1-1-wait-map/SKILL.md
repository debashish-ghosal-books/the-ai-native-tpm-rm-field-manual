---
name: tpm-1-1-wait-map
description: Matches tracker items, pull requests and deployments into one dated row per program, so you can see where programs wait (Play 1.1 of The AI-Native Technical Program Manager's Field Manual). Use when building the wait baseline, each quarter, or before a process change.
---

# Wait Map (Play 1.1)

Put eight dates in one row per program, each traced to its source row. Don't calculate the waits: a spreadsheet does that.

## Inputs

- The tracker export for five to ten programs that reached customers.
- The pull request export from the code host.
- The deployment log.
- Dates for the AI steps, such as evaluation runs and the vendor security review, if the owners have sent them.

## Steps

1. For each program, find its pull requests and deployments by ticket ID, branch name or release tag.
2. Fill the eight dates: request accepted, spec signed, first commit, pull request opened, first review, merge, first production deployment, and available to every customer. Copy each date as it appears and name the row it came from.
3. Write NOT FOUND where a date is missing, and name who is likely to know it.
4. List a pull request that could belong to two programs under "Unclear matches", with the reason.
5. Mark a change as "agent" only when the account name or commit message says so. Mark every other change "unknown".

## Output

One table with a row per program and the source ID beside every date, then the unclear matches, then the missing dates with who to ask.

## Limits

- Never estimate a date or compute a gap. Long date lists are where model arithmetic goes wrong without warning.
- Before anyone publishes the waits, a person opens the source for every date in two programs picked at random.
