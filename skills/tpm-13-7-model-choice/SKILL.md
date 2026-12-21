---
name: tpm-13-7-model-choice
description: Compares candidate models for one feature from your own evaluation results, cost, speed and contract terms, picks the cheapest model that passes every category and a fallback from another provider, and drafts the decision record (Play 13.7 of The AI-Native Technical Program Manager's Field Manual). Use at program start and every six months.
---

# Model Choice (Play 13.7)

Compare the short list on your own cases, cost, and terms. The product owner signs the decision.

## Inputs

- The threshold per category, the cost limit and the speed limit.
- Per model: results by category with counts, tokens sent and returned, price, and the time the slowest one in 20 takes. The results come from the same evaluation set, with each prompt given the same time to adjust, scored with the model names hidden.
- Contract terms per provider: region, training on your data, retention, notice before retirement, price changes.
- Expected conversations per month.

## Steps

1. Rule out models whose terms fail first, and say which term.
2. With code or a spreadsheet formula, build a table with every remaining model and every limit, marked pass or fail. If you can't run code, give the formulas and leave the results blank.
3. Compute cost per conversation and per month at the expected volume.
4. Name the cheapest model that passes every category.
5. Name the best fallback from another provider, and what it fails.
6. Name pairs of models whose scores are too close to separate with this many cases.
7. Draft the decision record: choice, reasons, what was given up, who signs, and the date to look again, six months by default.

## Output

The terms check, the pass-fail table, the costs, the choice and fallback, the close pairs, and the decision record.

## Limits

- Don't use what you know about these models or any public ranking.
- A model that fails one category fails. Don't average.
- If no model passes, say so, and name the closest with its gaps.
