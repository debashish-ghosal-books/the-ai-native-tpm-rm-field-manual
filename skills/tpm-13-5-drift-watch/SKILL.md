---
name: tpm-13-5-drift-watch
description: Samples live answers daily, scores them with the evaluation rubric, tracks seven-day averages, and investigates drift with no release behind it (Play 13.5 of The AI-Native Technical Program Manager's Field Manual). Use daily by machine, with a person reading the weekly summary.
---

# Drift Watch (Play 13.5)

Notice when answers change between releases, and find out why.

## Inputs

- A daily sample of live requests and answers, with personal data removed.
- The evaluation rubric (Play 13.2).
- Refusals, answer length and user ratings, with sample sizes.
- Changes in the period: documents added or removed from the index, provider notices, and traffic by type of question.

## Steps

1. Score the sample with the rubric, and chart scores, refusals, length and ratings as seven-day averages.
2. Alert the feature owner when an average moves past its limit, with the date the change began.
3. Check new kinds of questions apart from worse answers to old ones.
4. Find what the low-scoring answers share (document, topic, length, language or customer type), with counts.
5. Name the likely cause with evidence, or CAUSE NOT SHOWN, and one test that would confirm it. Check index changes and provider notices first.
6. Each month, add the worst-scoring requests to the evaluation set.

## Output

Daily: the averages and any alert. Weekly: the summary with causes, tests and new cases.

## Limits

- Report only moves larger than the sample size can explain.
- Don't blame the provider without a notice or a date that matches.
