---
name: tpm-7-1-model-size-test
description: Runs a recurring AI task on a small and a large model and scores both outputs against approved past outputs, blind (Play 7.1 of The AI-Native Technical Program Manager's Field Manual). Use once per recurring task, then at every model update or change to the task.
---

# Model Size Test (Play 7.1)

Find the smallest model that does the task as well as people need. Score with counts, not taste.

## Inputs

- Ten to twenty past inputs, each with an output a person approved.
- The task's instructions.
- Access to the two models, or their outputs for each input.

## Steps

1. Run each input through both models with the same instructions, and record the model names and versions.
2. Hide which model wrote which output, labeling them A and B in a random order per input.
3. For each output, count items missing from the approved output, claims with no source in the input (quoted), dates, owners or numbers that differ from the input, and broken instructions.
4. Total the counts by model across all inputs, then reveal the labels.

## Output

A table of counts per input and in total for each model, the date, and the model versions. A person picks the model and records the choice.

## Limits

- Counts and quotes only. Don't judge which output reads better.
- Keep hard reasoning, such as conflict checks across many PRDs, on the larger model unless the counts say otherwise.
