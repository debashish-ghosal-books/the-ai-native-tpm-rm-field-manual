---
name: tpm-4-3-prd-source-check
description: Compares an AI-written PRD with the inputs it came from, and lists unsourced claims, thin themes and skipped sections (Play 4.3 of The AI-Native Technical Program Manager's Field Manual). Use before any AI-drafted PRD goes to review.
---

# PRD Source Check (Play 4.3)

Show which parts of the PRD the inputs support. Don't suggest replacement text.

## Inputs

- The PRD.
- Every input it was written from (notes, transcripts, tickets, data), each with a name and date.

## Steps

1. Quote every number, date, constraint, regulation, customer claim and named requirement that no input supports, with its section.
2. For each customer theme, count the separate customers behind it and give one quote for each, up to five. Mark themes that rest on one customer.
3. List what an input says that the PRD leaves out or contradicts.
4. Check the sections models tend to skip: failure behavior, privacy and retention, accessibility, cost per request, and what happens when the model refuses or is wrong.
5. List the open questions the PRD states. If there are none, say so, since thin notes can't have answered everything.

## Output

Five lists in that order, each with quotes and locations.

## Limits

- "Supported" means you can quote the input. Close doesn't count.
- Each unsupported statement stays an assumption until the author finds a source or a person decides it.
