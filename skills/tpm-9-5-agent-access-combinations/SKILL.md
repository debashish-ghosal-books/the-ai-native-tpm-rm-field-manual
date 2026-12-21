---
name: tpm-9-5-agent-access-combinations
description: Checks every agent in the register for the dangerous combination of reading outsider text, reaching private data or secrets, and being able to send, publish or merge, and proposes how to split each task that has all three (Play 9.5 of The AI-Native Technical Program Manager's Field Manual). Use before any agent reads text outsiders can write, and when the register changes.
---

# Agent Access Combinations (Play 9.5)

Find the agents that combine all three kinds of access. The platform team and security decide the split.

## Inputs

- The agent register (Play 3.6), with each agent's inputs and who can write them, the data it can reach, its actions and tools, and its approval steps.

## Steps

1. For each agent, answer YES or NO with the register line that shows it:
   - A. Reads text an outsider can write, such as issues, outside pull requests, web pages or customer tickets.
   - B. Can reach private data or secrets.
   - C. Can send, publish, merge or change something.
2. For each agent with A, B and C:
   - Write one sentence an attacker could hide in the text, and what it would cause.
   - Show how to split the task, so no step has all three, with the reading step read-only on public data.
   - Say where a person approves (Play 3.2).
3. List agents with long-lived secrets (Play 9.4), and agents whose tool calls aren't logged.

## Output

A table (agent, A, B, C, evidence), then the split for each agent with all three, then the secrets and logging gaps.

## Limits

- Count links, images, and form posts as ways to send data out.
- "The prompt tells it not to" doesn't change a YES.
- Don't write working attack text. One sentence describing the attack is enough.
