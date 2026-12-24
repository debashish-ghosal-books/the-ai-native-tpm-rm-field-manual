---
name: tpm-2-4-meeting-commitments
description: Sorts a meeting transcript into decisions, commitments, suggestions and open questions, and drafts a confirm-or-reject message per person (Play 2.4 of The AI-Native Technical Program Manager's Field Manual). Use after any meeting an AI assistant recorded, before anything goes into the tracker.
---

# Meeting Commitments (Play 2.4)

Keep invented commitments out of the tracker. Sort what was said; don't summarize it.

## Inputs

- The transcript, with speakers and times.
- The list of people in the meeting.

## Steps

1. Sort each line into DECISIONS, COMMITMENTS, SUGGESTIONS or OPEN QUESTIONS, and quote the words with the speaker and time.
2. Count a line as a commitment only when a person speaks about their own work with a date. "Could," "should," "probably" and "let's try" never make one, and one person promising another's work is a suggestion.
3. Check the speaker on every commitment and decision. Transcripts often give a line to the wrong person when people talk over each other, so write SPEAKER UNKNOWN where the recording isn't clear.
4. Mark each decision that changes scope, a date or a risk, since those go to their owner (Play 4.6), not straight into the tracker.
5. Draft one message per person with only the lines that name them, asking them to confirm, correct or reject each one.

## Output

The four lists, then the messages.

## Limits

- Don't add an owner or a date nobody said.
- Nothing goes into the tracker until the person named confirms it.
