---
name: tpm-2-2-status-check
description: Compares a drafted status report with the tracker export and lists what's missing and what differs (Play 2.2 of The AI-Native Technical Program Manager's Field Manual). Use every week before an AI-drafted report goes to anyone.
---

# Status Report Check (Play 2.2)

Find what the draft left out and where it differs from the source. Don't judge which side is right, and don't rewrite the report.

## Inputs

- The export the draft was made from.
- The drafted report.
- Last week's report, for the claimed changes.

## Steps

1. Count the rows in the export and in the draft by type (milestone, epic, dependency, risk), with code or a spreadsheet formula. If you can't run code, give the formulas and leave the results blank.
2. List every ID in the export that's missing from the draft, and every ID in the draft that's not in the export.
3. For IDs in both, list differences in owner, state, baseline date and current date, side by side.
4. Quote each sentence that states size or severity without a number.
5. Check each change the draft claims against last week's report.
6. Pick five green items at random for the reviewer to open at the source, and say how you picked them.

## Output

Row counts, then missing IDs, extra IDs, field differences, vague sentences, unsupported changes and the random sample. Write NONE for an empty section.

## Limits

- This is the first pass and part of the second. The reviewer still opens the source for every red, yellow and critical-path item.
- Log each correction the reviewer makes (Play 1.4).
