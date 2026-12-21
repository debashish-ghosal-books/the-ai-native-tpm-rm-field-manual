---
name: tpm-8-1-agent-ready-check
description: Checks whether a ticket is ready for a coding agent to start (Play 8.1 of The AI-Native Technical Program Manager's Field Manual). Use before a ticket moves into the agent-ready state, or when someone edits a ticket in that state.
---

# Agent-Ready Check (Play 8.1)

Judge one ticket against the spec gate. Don't write code, and don't improve the ticket.

## Inputs

- The ticket, with its acceptance criteria and comments.
- The linked decision records, data contracts and interface files. If the ticket links one you don't have, report it as NOT CHECKED.
- If the ticket was already agent-ready, its earlier version, so you can compare the criteria.

## Steps

1. Read each acceptance criterion and decide whether a test could pass or fail it. Quote any that can't be tested, such as "respond helpfully."
2. Check that the ticket links every interface the work touches, as a file with a version.
3. Look for open questions in the ticket and its comments: "TBD," "as appropriate," a question nobody answered, or a choice two people disagree on. Quote each one.
4. Look for decisions the work needs that no record covers. Name them as questions, since you can't see decisions made in meetings.
5. If you have an earlier version, list the criteria that changed since the ticket passed the gate.

## Output

READY or NOT READY, then the shortest list of questions for the ticket's author, each with the line it comes from.

## Limits

- Never answer an open question yourself.
- A person moves the ticket. This check only informs them.
- Ask the product manager about decisions nobody wrote down before the ticket moves.
