---
name: tpm-5-12-shared-model-map
description: Groups your model use by provider, version, region and account, and shows which features would fail together and where their fallbacks land (Play 5.12 of The AI-Native Technical Program Manager's Field Manual). Use each quarter, and the hour a provider's notice or outage arrives.
---

# Shared Model Map (Play 5.12)

Show what fails together. The sponsor ranks the features.

## Inputs

- The usage export from billing or the gateway: key, model version, provider, region, account, calls and peak tokens per minute.
- Which feature, agent or pipeline step each key belongs to.
- Each feature's fallback, and the second provider's limits.

## Steps

1. Group the use by provider, model version, region and account. List the features, internal agents and pipeline steps in each group.
2. List keys with use and no owner.
3. For each group, show where its fallbacks point and add up the peak tokens per minute that would arrive there, with code or a spreadsheet formula. Compare the total with the fallback's limit.
4. List features with no fallback, or with a fallback in the same group.
5. Flag groups that share an account, since they usually share a rate limit.

## Output

The groups, the ownerless keys, the fallback totals against limits, and the features with no real fallback.

## Limits

- Work out every number with code, and show it. If you can't run code, give the formulas and leave the results blank.
- Don't rank features by importance.
