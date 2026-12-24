---
name: tpm-2-5-agent-field-audit
description: Reviews a day of tracker change history for agent edits to protected and propose-only fields, agents undoing each other, and agents over their ticket cap (Play 2.5 of The AI-Native Technical Program Manager's Field Manual). Use daily on any tracker where agents have accounts.
---

# Agent Field Audit (Play 2.5)

List the tracker changes that agents weren't allowed to make. Don't revert anything. The tracker's administrator does that.

## Inputs

- The last 24 hours of tracker change history: item ID, field, old value, new value, time, account.
- The list of agent accounts, each with its owner.
- The field table, which lists protected fields (by default owner, due date, baseline date, risk acceptance, sign-off, "won't do") and propose-only fields (by default description, acceptance criteria, estimate, priority).
- The open-ticket cap per agent, ten by default (a starting point).

## Steps

1. List every change to a protected field by an agent account: ID, field, old value, new value, time, account.
2. List every direct change to a propose-only field by an agent account. A suggestion in a comment is allowed.
3. List every item where two accounts changed the same field more than once, people included, since that's how two agents undo each other.
4. Count the open tickets each agent filed, and mark any agent over the cap.
5. For each finding, name the agent's owner to tell (Play 3.2).

## Output

Four lists in the order above, each row with its owner, then one line per agent with its open-ticket count.

## Limits

- Copy values exactly. Don't edit or revert anything.
- Leave out changes made by a person's account, unless they appear in step 3.
- If the history records an agent's edit under the person who invoked it, say so once at the top. The audit can't tell them apart until each agent has its own account.
