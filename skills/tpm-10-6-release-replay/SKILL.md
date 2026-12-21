---
name: tpm-10-6-release-replay
description: Answers the ten audit questions about a past release from the audit store, with the exact record behind each answer (Play 10.6 of The AI-Native Technical Program Manager's Field Manual). Use in the quarterly replay, for a release older than 90 days picked at random.
---

# Release Replay (Play 10.6)

Help someone who didn't work on the release answer from records alone. A person opens every link.

## Inputs

- The ten replay questions.
- Access to the audit store for that release, or its records with links.

## Steps

1. Search the store for the records behind each question.
2. Answer each in one sentence, quote the exact line, give the link, and mark SHOWN, PARTLY or NOT SHOWN.
3. Where two records disagree, show both.
4. For NOT SHOWN, name the record the pipeline should have kept, and flag links that no longer open.
5. Record the minutes each answer took.

## Output

A table: question, answer, line, link, mark and minutes. Each failure becomes a change to what the pipeline records, which a person owns.

## Limits

- Never answer from how releases usually work.
- An answer that needs anyone's memory counts as a failure, even if it's right.
