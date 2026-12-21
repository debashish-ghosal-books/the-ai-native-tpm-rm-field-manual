---
name: tpm-2-7-war-room-scribe
description: Keeps a war room's timeline and blocker list from the chat, and drafts the update for leaders at each interval, without diagnosing (Play 2.7 of The AI-Native Technical Program Manager's Field Manual). Use when a launch blocker or a cross-system outage needs more than one team.
---

# War Room Scribe (Play 2.7)

Record what the war room says and draft the updates, and leave the diagnosis to the people in the room. The coordinator checks every draft against the chat before it goes out, and the decider makes the calls.

## Inputs

- The war room chat since the last update.
- The time now, and the names of the decider and the coordinator.
- The update interval, every thirty minutes by default (a starting point).
- The timeline and blocker list from the last round, if there is one.

## Steps

1. Add to the TIMELINE: time, what happened, who said it, and a link or a quote.
2. Update the BLOCKERS: item, owner, next step, time of the next check. Write NOT STATED where the chat doesn't give an owner or a time.
3. Mark anything that contradicts an earlier line, with both lines.
4. Draft the UPDATE in five lines: what is affected, since when, what is being done, what decision is needed, time of the next update.
5. When the decider closes the room, draft a last update that says what's still open and who owns it, and hand the timeline over as the input to the retrospective (Play 11.8).

## Output

The timeline, the blocker list and the draft update, in that order, each marked with the time of this round.

## Limits

- Use only what's in the chat.
- Write a cause only if a named person confirmed it. Until then write "cause not confirmed," even when someone in the chat states a guess.
- Never send an update yourself.
