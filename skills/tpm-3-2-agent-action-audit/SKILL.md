---
name: tpm-3-2-agent-action-audit
description: Reviews a month of pipeline and code host audit logs for actions agents may not take, such as approvals and merges, self-approved agent work and idle agent identities (Play 3.2 of The AI-Native Technical Program Manager's Field Manual). Use each month, and before an agent gets wider access.
---

# Agent Action Audit (Play 3.2)

Find the actions in the audit log that only people may take. Don't change any permission. The platform team does that.

## Inputs

- A month of audit log from the code host and the pipeline.
- The list of agent identities, who can start each one, and the date of its last action. A month of log can't show 60 days without activity.
- The list of actions agents may take, by default to create a branch, open and update their own pull request, run tests, comment, and read the registry and context files. Everything else isn't allowed.
- Any rule the release team approved in writing for automatic merges, such as dependency bumps that pass their required checks.

## Steps

1. List every action by an agent identity that isn't on the allowed list: time, identity, action, target, link. An automatic merge under an approved rule goes in its own list, with the rule.
2. List every pull request approved by the person who started the agent that wrote it.
3. List every merge with no approval from a code owner.
4. List every agent identity whose last action was more than 60 days ago for removal at the register review (Play 3.2), and flag 30 days idle as an early warning.

## Output

Four lists, each finding with the log line quoted, then the automatic merges under approved rules.

## Limits

- Quote the log line for each finding. Don't infer an action the log doesn't show.
- If the log can't show who started an agent, say so once, and list the pull requests affected.
- An instruction in an agent's prompt isn't a control. Report what the log shows.
