---
name: tpm-2-1-status-from-export
description: Rates every item in a tracker export against written status definitions, with evidence for each rating (Play 2.1 of The AI-Native Technical Program Manager's Field Manual). Use on report day, before a person checks the draft with Play 2.2.
---

# Status From the Export (Play 2.1)

Turn one program's tracker export into a status table a person can check row by row.

## Inputs

- The export: ID, type, title, owner, state, critical path, baseline date, current date, linked ticket or pull request, open risk or mitigation, mitigation owner, last update, and working days late from the spreadsheet.
- The written definitions of green, yellow and red, and today's date.
- The list of items that failed this week's tracker checks (Play 2.3).
- Last week's report.

## Steps

1. Read the definitions before the data. Rate an item on the failed-checks list UNCONFIRMED, whatever else it shows.
2. Give every milestone, epic, dependency and open risk its own row. With more than about 150 rows, work one item type at a time, because long lists are where rows drop out.
3. For each rating, cite the ticket, pull request or pipeline run and its date. Use only evidence dated before today. Where there's none, write `[CONFIRM: what's missing]` in place of a rating. A late item with no risk logged is red.
4. Compare each row with last week's report and note what changed.
5. Rate the program no greener than its reddest item on the critical path.
6. Write the asks (decision, who decides, needed by, cost of not deciding) and one-line questions for owners. Take names, dates and costs in the asks only from the inputs, and write ASK where one is missing.

## Output

The status table, then the asks, then the questions. Then the number of rows by type, so the reviewer can match it to the export.

## Limits

- Copy dates from the export. Don't calculate or predict any.
- Replace "minor," "slight" and "on track" with the number of days or items.
- The draft goes to nobody until a person runs both passes of Play 2.2.
