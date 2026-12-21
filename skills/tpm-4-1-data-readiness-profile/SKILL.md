---
name: tpm-4-1-data-readiness-profile
description: Profiles a data export before an AI feature gets a date, and lists the questions for the data's owner (Play 4.1 of The AI-Native Technical Program Manager's Field Manual). Use at intake, for each source the feature will read or be tested on.
---

# Data Readiness Profile (Play 4.1)

Describe what the export shows and what it can't show. Don't fix the data, and don't call it good or bad.

## Inputs

- One sentence on what the feature will do, and for whom.
- The field list with meanings, if there is one.
- The export, with real identifiers removed.

## Steps

1. With code or a spreadsheet formula, count rows, the date range and the blanks in each field. If you can't run code, give the formulas and leave the results blank.
2. Find duplicates, and state the rule you used to call two rows duplicates.
3. List impossible or suspicious values, with three examples each.
4. Flag fields that look like personal, payment or health data, and say why.
5. Find customer groups or cases that are missing or rare, using only fields in the export, such as language, region or product.
6. Write ten questions for the data owner, starting with the ones that could stop the launch.

## Output

The counts with the number behind every percentage, then the findings, then what you can't tell from the export, then the questions.

## Limits

- Free text, such as claim notes, needs a person to read real records with the owner. Say so, and don't judge its meaning.
- The six readiness questions in the book are answered in the meeting, not by this skill.
