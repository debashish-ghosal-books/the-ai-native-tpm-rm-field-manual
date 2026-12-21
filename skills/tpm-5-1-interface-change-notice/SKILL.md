---
name: tpm-5-1-interface-change-notice
description: Drafts the notice for a breaking interface change from the diff, the registered consumers and a code search (Play 5.1 of The AI-Native Technical Program Manager's Field Manual). Use on a pull request whose breaking-change check failed, before any consumer migration starts.
---

# Interface Change Notice (Play 5.1)

Tell every consumer what changes and where their code uses it. Leave the dates to people.

## Inputs

- The diff of the interface file.
- The registered consumers (Play 5.9).
- Access to search the consumer repositories, or the search results.

## Steps

1. Search every consumer repository for each changed field, endpoint and message. Record the search terms you used.
2. List each change field by field: old, new, and whether old callers fail or silently get a different value. Put silent changes, such as a new unit, time zone or default, first.
3. For each consumer, list the files and lines that use a changed part.
4. Mark consumers on the register with no match as CONFIRM, and callers you found that aren't registered as UNREGISTERED.
5. Write the steps (add the new version, move the consumers, remove the old one) with the dates blank, and a test each consumer can run to show it has moved.

## Output

The notice, ready for the provider team to date and send, then the search terms.

## Limits

- Never say a consumer is safe because the search found nothing.
- Don't open the migration pull requests from this skill. Each consumer team reviews and merges its own.
