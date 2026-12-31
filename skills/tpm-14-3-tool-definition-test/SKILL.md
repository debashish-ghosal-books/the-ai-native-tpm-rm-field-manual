---
name: tpm-14-3-tool-definition-test
description: Tests changed tool definitions by running customer-style tasks through common agent frameworks against the current and the proposed definitions (Play 14.3 of The AI-Native Technical Program Manager's Field Manual). Use at every change to a tool that other people's agents call.
---

# Tool Definition Test (Play 14.3)

Find out whether agents still pick the right tool with the right inputs after the change.

## Inputs

- The current tool definitions: name, description and input schema.
- The proposed definitions.
- Common things customers ask for.
- Access to at least two common agent frameworks and a model to run them.

## Steps

1. Write 20 tasks the way customers talk, each with the right tool and inputs, or NO TOOL. Add five tasks where two tools look right, and tasks the tools should refuse.
2. Run every task against both sets of definitions, three times each, and record the tool and inputs the agent chose.
3. Count tasks where the choice got worse or better, check Play 13.2's paired comparison (`worse - better > 2 * sqrt(worse + better)`), and quote the description words that likely changed it.
4. List changes that break a saved call: a removed tool, or a renamed or newly required input.
5. List calls that change data where a retrying agent could act twice, and the idempotency key that would prevent it.

## Output

A table of tasks with the choices under each version, the counts, the breaking changes and the retry risks.

## Limits

- Run the tasks in a test environment, so no tool call changes real data.
- Don't reuse words from the descriptions in the tasks.
- A removed tool or renamed input is breaking, whatever the task results show.
