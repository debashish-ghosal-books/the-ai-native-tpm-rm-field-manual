---
name: tpm-5-8-retrieval-source-review
description: Reviews the documents and data behind an AI feature that answers from them, using real questions and the passages it retrieved, and names the owner of each source to fix (Play 5.8 of The AI-Native Technical Program Manager's Field Manual). Use before the first index is built and at every content change.
---

# Retrieval Source Review (Play 5.8)

Check the documents and passages the feature answers from. Every finding names a document, so its owner can fix it.

## Inputs

- The list of sources, with name, owner, last update, number of documents, refresh schedule.
- Ten or more real customer questions, with the passages the feature retrieved for each.
- The age after which a source counts as stale, 12 months by default (a starting point).

## Steps

1. List sources with no owner, no refresh schedule, or no update within the stale age.
2. List questions answered from an out-of-date passage. Quote the passage with its date.
3. List questions where two passages disagree. Quote both.
4. List questions with no useful passage, as candidate gaps for the source owners.
5. List passages that contain personal data or look internal-only, as content the index must not read.
6. For each major source with no evaluation case, propose one, so a content change that hurts answers fails the evaluation (Play 13.2).

## Output

Six lists in the order above, each finding with its document and owner, then the sources and owners to add to the dependency table (Play 5.2).

## Limits

- Judge the passages, not the final answer.
- Don't rewrite any source document.
- Personal data you find goes to its owner and the privacy review. Don't copy it into the output beyond what identifies the passage.
