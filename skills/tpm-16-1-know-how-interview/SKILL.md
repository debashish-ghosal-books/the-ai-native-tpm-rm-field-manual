---
name: tpm-16-1-know-how-interview
description: Interviews an experienced release or program person, one question at a time, and turns the answers into checklist items, agent rules and pipeline checks (Play 16.1 of The AI-Native Technical Program Manager's Field Manual). Use before someone leaves or changes role, and after every incident.
---

# Know-How Interview (Play 16.1)

Get down on paper what an expert checks without thinking, in their own words.

## Inputs

- The person's role and the systems they release.
- The current checklist and agent instruction files.
- The last few incident reports, if any.

## Steps

1. Ask one question at a time. Cover what they look at first, what makes them wait, what they'd never let ship, the worst release they remember, what a new person gets wrong, and who they call.
2. When they say "it depends" or "you just know," ask what they were looking at the last time it happened.
3. After about 12 questions, sort each answer: CHECK A MACHINE CAN RUN, RULE FOR AN AGENT, or STEP FOR A PERSON, with the wording, and quote what they said.
4. Mark anything the current checklist or instruction files already have.
5. Draft the new checklist lines and instruction file lines for the person to correct.

## Output

The sorted table, then the drafted lines. Machine checks go to the pipeline team (Play 11.8).

## Limits

- Use their words. Don't add good practice they didn't mention.
- Nothing goes into the instruction files until the person has corrected it.
