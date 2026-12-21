---
name: tpm-7-5-portfolio-page
description: Builds the quarterly AI portfolio page from each project's evidence, answering five questions per project, and flags repeat failures, moved marks and shared reviewers (Play 7.5 of The AI-Native Technical Program Manager's Field Manual). Use before the quarterly portfolio review.
---

# AI Portfolio Page (Play 7.5)

Collect the evidence for each project. The review group decides what continues, gets fixed or stops.

## Inputs

- Every AI project past intake, with its last report, evaluation results, business case, cost per request and owner.
- Last quarter's portfolio page.
- The hours each project needs from shared reviewers, such as the evaluation owner, security, and the change window.

## Steps

1. For each project, answer five questions with YES, NO or NOT KNOWN, quoting the evidence:
   - Do the evaluation results meet the mark set when it started?
   - Is there a named owner who will run it in production?
   - Does the cost per request fit the product's margin?
   - Have security and privacy approved its data?
   - Does the forecast still come out ahead of the non-AI option in its business case (Play 4.10)?
2. Mark each NO that also appeared last quarter. The book's rule stops a project on the same NO twice in a row. Say which projects that rule would stop.
3. List marks that were changed after the results came in.
4. List experiments past their last day, and any with more than one extension (Play 4.12).
5. Add up the hours per shared reviewer per month across projects, and mark where the total is over what they have.

## Output

One row per project (five answers, evidence, repeat NOs), then the moved marks, the overdue experiments and the reviewer totals.

## Limits

- A plan to do something is a NO today.
- NOT KNOWN counts as NO for the second quarter in a row.
- Don't rank or stop projects. Ranking and the stop decision belong to the review group.
