---
name: tpm-13-3-shadow-diff
description: Groups the differences between an old service and its AI-written rewrite on shadow traffic, and flags wrong results first (Play 13.3 of The AI-Native Technical Program Manager's Field Manual). Use daily while a rewritten service runs on shadow traffic, until no unexplained difference remains.
---

# Shadow Diff (Play 13.3)

Explain every difference, so a person can decide which are fixes and which are regressions.

## Inputs

- The differing pairs: request, old response and new response, with personal data removed.
- The total requests compared.
- What the rewrite was meant to change on purpose.
- The old code, if you can read it.

## Steps

1. Compare the responses field by field, and group the differences by cause, with the count, share of all requests and three examples each.
2. Mark each group INTENDED, HARMLESS FORMAT CHANGE, BREAKS A CONSUMER or WRONG RESULT, and put wrong results first, however rare.
3. Where you can read the old code, say what in it explains the difference.
4. List pairs you couldn't explain, by ID.
5. Draft one test case per group.

## Output

The groups, the unexplained pairs and the test cases. The counts add up to the differing pairs.

## Limits

- Never write "safe to switch."
- Keep side effects such as writes and payments off in the shadow copy.
