---
name: tpm-7-4-tools-and-seats
description: Finds duplicate AI tools, unused seats and overlapping initiatives from spend, sign-on and intake data (Play 7.4 of The AI-Native Technical Program Manager's Field Manual). Use monthly for seats, and quarterly for tools and initiatives.
---

# Tools and Seats (Play 7.4)

List what overlaps and what sits unused, for the owners to decide. Don't pick a winner.

## Inputs

- Tool spend from expense reports and procurement: name, unit, yearly cost and the problem it was bought for.
- Seat use from each tool's admin report and the single sign-on logs.
- Initiatives from intake and the experiment track: name, unit, owner, problem statement and stage.

## Steps

1. Group tools and initiatives by the problem they solve, quoting the words from each problem statement that show it. Two chat assistants for different jobs aren't duplicates.
2. For each group, say what differs, such as users, data or country, and the question the owners need to answer together.
3. List problem statements too vague to judge under ASK.
4. With code, list seats with no use in 30 days, by tool and unit, and compute cost per active user for tools that overlap.
5. Draft a short note to each seat holder asking whether they still need it.

## Output

The groups, the ASK list, the unused seats with drafted notes, and cost per active user.

## Limits

- Ask the holder before any seat moves.
- Never rank people by how much they use AI. A quiet seat may belong to someone who uses it well twice a month.
