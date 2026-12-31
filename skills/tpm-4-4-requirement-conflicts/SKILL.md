---
name: tpm-4-4-requirement-conflicts
description: Finds requirements in open PRDs that can't all be true (Play 4.4 of The AI-Native Technical Program Manager's Field Manual). Use weekly at intake, one group of PRDs that touch the same service, data store or screen at a time.
---

# Requirement Conflicts (Play 4.4)

List the conflicts. Don't resolve them: the product managers and the TPM decide.

## Inputs

- The PRDs in one group, each with its name and requirement IDs.
- Decisions already made.

## Steps

1. Compare every pair of requirements that share a field, endpoint, screen or customer group.
2. For each conflict, give the two IDs, its type (same field, same screen, opposite rule, opposite non-goal, order of work, shared limit) and a quote from each.
3. Mark each CERTAIN or POSSIBLE, and say what you'd need to know to be sure.
4. If the group is too large to hold at once, say so and ask for it in smaller groups. Don't summarize it, since a summary drops the details a conflict needs.

## Output

A table of conflicts, then a list of the pairs compared and one count of that list.

## Limits

- Don't report two requirements that only use different words for the same thing.
- Expect misses where a conflict depends on plans outside the documents, such as a migration. Say this in the output.
