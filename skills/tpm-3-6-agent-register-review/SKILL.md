---
name: tpm-3-6-agent-register-review
description: Compares the agent register with the identities in the code host, tracker and pipeline, and lists unregistered agents, idle agents and agents without an owner (Play 3.6 of The AI-Native Technical Program Manager's Field Manual). Use at the quarterly register review.
---

# Agent Register Review (Play 3.6)

Check that every agent has a current owner, and that the register matches what's really running.

## Inputs

- The agent register: owner, identity, permissions, instruction files, systems and monthly cost.
- The service identities from the code host, the tracker and the pipeline, with their last activity.
- The current staff list, or the owners' status.
- Each agent's failures, review findings and cost for the quarter.

## Steps

1. List identities that act like agents and aren't in the register, such as service accounts that open pull requests or edit tickets.
2. List registered agents with no task in the last 60 days, or the period your team set.
3. List agents whose owner has left or changed teams.
4. Compare each agent's permissions in the systems with the register, and list any it holds beyond the register.
5. Sum each agent's failures, findings and cost, so each owner gets their own list.

## Output

Four lists (unregistered, idle, ownerless, extra permissions), then one short summary per owner.

## Limits

- Don't remove or change anything. A person acts on the lists.
- Mark an identity as an agent only when its name, its settings or its activity shows it. Mark the rest UNKNOWN.
