---
name: tpm-13-3-shadow-diff
description: Groups the differences between a live version and a new one on shadow traffic, for a new model or prompt or for a service an agent has rewritten, and puts wrong results first (Play 13.3 of The AI-Native Technical Program Manager's Field Manual). Use before switching a feature to a new model or prompt, and daily while a rewritten service runs in shadow, until no unexplained difference remains.
---

# Shadow Diff (Play 13.3)

Explain every difference, so a person can decide which are improvements and which are regressions.

## Inputs

- What changed: a model or prompt, or a rewritten service.
- The differing pairs, with personal data removed. For a model or prompt: question, live answer, new answer, and the source text each one had. For a service: request, old response, and new response.
- The total conversations or requests compared.
- What the change was meant to do on purpose.
- For a service, the old code, if you can read it.

## Steps for a New Model or Prompt

1. Group the differences: same facts in other words, shorter or longer, format change, different refusal, different fact. Give the count, the share of all conversations, and three IDs for each group.
2. For every "different fact," say which answer the source supports, with the quoted line, or NEITHER. Put these first, however rare.
3. List format changes that could break a customer's tool.
4. Draft one new evaluation case for each group that matters.
5. Name the five pairs a person should read first.

## Steps for a Rewritten Service

1. Compare the responses field by field, and group the differences by cause, with the count, share of all requests, and three examples each.
2. Mark each group INTENDED, HARMLESS FORMAT CHANGE, BREAKS A CONSUMER, or WRONG RESULT, and put wrong results first, however rare.
3. Where you can read the old code, say what in it explains the difference.
4. List pairs you couldn't explain, by ID.
5. Draft one test case per group.

## Output

The groups, the pairs to read first or left unexplained, and the new cases. The counts add up to the differing pairs.

## Limits

- Never write "safe to switch," and don't say which version is better overall. The feature owner decides per group.
- Don't judge a fact without its source.
- Keep side effects such as messages, writes, and payments off in the shadow copy.
