# Skills

Agent skills for some plays in *The AI-Native Technical Program Manager's Field Manual*. Each folder holds a `SKILL.md` that an AI harness with skills, such as Claude Code, can load: copy the folder into your harness's skills folder (for Claude Code, `.claude/skills/`). The skill does the same job as the play's prompt, with the steps and checks written out. Take out secrets and personal data before you give it anything.

| Skill | Play | What it does |
|---|---|---|
| [`tpm-1-1-wait-map`](tpm-1-1-wait-map/SKILL.md) | 1.1 | Matches tracker items, pull requests and deployments into one dated row per program, so you can see where programs wait |
| [`tpm-1-4-quarterly-results`](tpm-1-4-quarterly-results/SKILL.md) | 1.4 | Drafts the PMO's half-page quarterly report of results from the correction log and the wait table |
| [`tpm-2-1-status-from-export`](tpm-2-1-status-from-export/SKILL.md) | 2.1 | Rates every item in a tracker export against written status definitions, with evidence for each rating |
| [`tpm-2-2-status-check`](tpm-2-2-status-check/SKILL.md) | 2.2 | Compares a drafted status report with the tracker export and lists what's missing and what differs |
| [`tpm-2-4-meeting-commitments`](tpm-2-4-meeting-commitments/SKILL.md) | 2.4 | Sorts a meeting transcript into decisions, commitments, suggestions and open questions, and drafts a confirm-or-reject message per person |
| [`tpm-2-8-site-handoff`](tpm-2-8-site-handoff/SKILL.md) | 2.8 | Drafts the end-of-day handoff from one site to the next, including the agent tasks still running and who reviews their output |
| [`tpm-8-1-agent-ready-check`](tpm-8-1-agent-ready-check/SKILL.md) | 8.1 | Checks whether a ticket is ready for a coding agent to start |
| [`tpm-8-2-merge-readiness-check`](tpm-8-2-merge-readiness-check/SKILL.md) | 8.2 | Compares an agent's pull request with the team's merge checklist before review |
| [`tpm-8-5-test-trace`](tpm-8-5-test-trace/SKILL.md) | 8.5 | Traces tests to acceptance criteria and finds criteria no test really checks |
| [`tpm-8-12-template-gap-check`](tpm-8-12-template-gap-check/SKILL.md) | 8.12 | Compares a service with the starter template and lists the release defaults it lacks |
