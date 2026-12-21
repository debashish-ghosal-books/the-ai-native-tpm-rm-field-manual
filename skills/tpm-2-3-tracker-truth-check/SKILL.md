---
name: tpm-2-3-tracker-truth-check
description: Compares a tracker export with the pull requests behind it, works out the share of items that match, and drafts one question per failed item for its owner (Play 2.3 of The AI-Native Technical Program Manager's Field Manual). Use every week before anyone drafts the status report.
---

# Tracker Truth Check (Play 2.3)

Find the tracker items that don't match the work, before a report is built on them. Don't fix the tracker.

## Inputs

- A tracker export for the program, with ID, owner, state, due date, date of the last confirmation and last update.
- The pull requests merged or open in the same period, with the tracker IDs they name.
- Today's date.

## Steps

1. Run four checks on every item:
   - STATE: in progress with all its pull requests merged, or done with a pull request still open.
   - DATE: due within 30 days, with the last confirmation more than 14 days old or missing.
   - SILENCE: in progress with no commit, comment, or state change for seven working days.
   - UNTRACKED: a merged pull request that doesn't name a tracker ID.
2. For each failure, show the two facts that conflict, each with its ID and date.
3. With code or a spreadsheet formula, count the items that fail any check once, and divide the rest by all items in scope. If you can't run code, give the formulas and leave the results blank.
4. Mark every item that fails as unconfirmed. None of them may be rated green.
5. Draft one question per failed item for its owner, in one sentence that can be answered with yes, no, or a date, such as "The ticket says April 16. Is that still your date?"
6. Below 90% (a starting point), say that the unconfirmed list goes to the team leads before the report goes to anyone else.

## Output

The match share as the first line, then a table of failed items (ID, check, the two conflicting facts, owner), then the owner questions.

## Limits

- Don't guess which side is right, and don't change any item.
- If the export has no field for a check, say so once at the top and skip that check.
- For work that doesn't produce pull requests, such as contracts or legal reviews, run only the date check, and accept a dated message from the owner as proof.
