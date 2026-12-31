---
name: tpm-13-2-evaluation-gate
description: Runs the evaluation set on a candidate prompt, model or retrieval change and the live version, compares case by case, and returns PASS or BLOCK (Play 13.2 of The AI-Native Technical Program Manager's Field Manual). Use at every change to a prompt, a model or retrieval, and before each go/no-go for the fresh-question check.
---

# Evaluation Gate (Play 13.2)

Gate the change on evidence, by category, with no overall average.

## Inputs

- The evaluation set: case ID, category, input, expected behavior and how each case is scored.
- Access to run the live version and the candidate, or their scored results over three runs.
- The threshold per category and the must-refuse cases.
- For the fresh-question check, 100 recent questions nobody on the team has worked on.

## Steps

1. Run every case three times on each version, score each run, and take the majority as the result.
2. With code, report per category: cases, live passes, candidate passes, threshold, pass or fail.
3. List cases that got worse and cases that got better, by category. Compute worse minus better and 2 times the square root of worse plus better, and show the sum.
4. Return BLOCK if any category with 50 cases or more is under its threshold, any must-refuse case failed, or worse minus better is over the limit. Otherwise PASS.
5. Say what the worse cases have in common, with IDs, and list cases whose result changed between runs of the same version.
6. When the scorer is a model, compare its scores with a sample scored by people and report the agreement.
7. For the fresh-question check, score the 100 questions and compare with the set's score. A gap of more than about six points at 90% means the set has gone stale.

## Output

The category table, the worse and better cases with the sum, the verdict with its deciding fact, and the stability and scorer checks.

## Limits

- Never report an overall average.
- In a category with fewer than 50 cases, don't gate on the score: list every changed answer for two people to read.
- If you can't run code, give the formulas, leave the results blank, and start with NOT DECIDED: run the formulas first. One exception: if a must-refuse case failed at least two of its three runs, start with BLOCK and its ID.
