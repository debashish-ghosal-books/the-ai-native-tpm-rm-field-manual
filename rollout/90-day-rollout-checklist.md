# 90-Day Rollout Checklist

From *The AI-Native Technical Program Manager's Field Manual*, Appendix M.

This checklist puts the first weeks from every chapter's field card into one sequence, following the three phases of Play 14.7. Days 1 to 30 measure and list what exists, Days 31 to 60 turn on the gates for one program, and Days 61 to 90 add the release evidence and measures, extend the gates, and present the first readout. Skip the areas your company doesn't have, such as client apps or a public API, and keep active launches running throughout. Give every row an owner and a date before Day 1. See Chapter 14.

## Before Day 1

| Item | Plays | Owner | Done by |
|---|---|---|---|
| Name the executive sponsor | 14.2 | | |
| Get the sdlc-squad kit into your AI harness and write your organization file (Appendix N) | Appendix N | | |

## Days 1 to 30: Measure and List

Change no process in this phase. Every list becomes the baseline the later phases are measured against.

| Item | Plays | Owner | Done by |
|---|---|---|---|
| Pick the first program for the rollout | 14.7 | | |
| Pull dates for recent programs, tag each change by author type, map the waits, and publish the three longest | 1.3 | | |
| Pull the stage waits from before the AI rollout and now | 14.1 | | |
| Write the rating definitions, and run the AI-drafted status report next to the usual one | 1.1 | | |
| Add the row count against the export and the oldest-blockers table; start the check and the correction log | 5.1, 5.2, 1.8 | | |
| Sit in on one release and list its manual steps | 1.2 | | |
| List every agent and agent tool, and the account each uses; draft the permission list | 6.8 | | |
| List every AI feature with its prompts, model versions, and where each is edited | 9.2 | | |
| Add each AI vendor to the dependency table with its retirement policy | 9.1, 9.14 | | |
| List the interfaces on the critical path of the top two programs, with owners and consumers | 3.8 | | |
| Report reruns and runner minutes per merged change by author type | 4.1 | | |
| List the AI tools and pilots you know about | 4.7 | | |
| Tag changes by author type and kind, and compute the split failure rates and recovery times | 8.7 | | |
| List the AI signals each AI feature should watch | 8.1 | | |
| List each AI feature's model endpoints and hosting by region | 10.5 | | |
| List the AI prompts and settings built into client apps, and plan their move to the server | 11.1 | | |
| Record store review times and update curves from recent releases | 11.11 | | |
| List the long-lived secrets in pipelines | 12.4 | | |
| Run the task sort with each release and program manager | 13.1 | | |
| Draft the decision list and the charter with its AI rules, and review both with product, engineering, legal, security, and go-to-market | 1.4, 1.5 | | |
| Draft the policy for the sponsor, and propose the shared goals | 14.2, 14.4 | | |

**Day 30 checkpoint:** publish the charter and the decision-rights table (Appendix E). Present the three longest waits and the baseline measures. Agree on a date to settle shared schemas with the other TPMs and release managers (Play 1.7).

## Days 31 to 60: Gates on the First Program

Play 14.7 names four gates for this phase: the spec gate, the contract check, agent identities, and the evaluation gate. The other rows support them.

| Item | Plays | Owner | Done by |
|---|---|---|---|
| **Spec gate:** run the test-outline check and the unsourced-claims check on specs entering the build (Appendix A) | 2.1, 2.2 | | |
| Add the change request for late changes, and start the weekly conflict check on one shared service | 2.7, 2.5 | | |
| Draft the intake tiers with the AI and data questions | 2.10 | | |
| **Contract check:** rewrite the program's dependencies as contracts, and add the breaking-change check to the providers' pipelines (Appendix B) | 3.2, 3.1 | | |
| Set the escalation rule, and have an agent draft the first escalations | 3.4 | | |
| **Agent identities:** move agents to their own identities with the permission list enforced (Appendix F) | 6.8 | | |
| Add the agent-ready tracker state and the merge checklist | 6.1, 6.2 | | |
| Set the agent retry cap and the runner priority classes | 4.1, 4.2 | | |
| **Evaluation gate:** move prompts and settings into version control, pin model versions, and gate the top AI feature's pipeline on its evaluation set (Appendix I) | 9.2, 9.7, 9.3 | | |
| Release AI configuration through its own pipeline, and set cost limits for AI features in production | 7.6, 7.2 | | |
| Replace the status meeting's readout with the checked AI-drafted report | 1.1, 5.1 | | |
| Set the leading signals for the next milestone, and produce the first range forecast | 5.3, 5.6 | | |
| Publish the AI tool intake form and the approved list (Appendix D) | 4.6 | | |
| Draft the first manual release step as pipeline code, and review it as code | 1.2 | | |
| Put a proxy registry in front of package installs for one critical-path repository | 12.1 | | |
| Add the infrastructure and workflow policy checks, and move the first pipelines to short-lived credentials | 12.3, 12.4 | | |
| Add the specification diff for the main public API, and schema validation for AI fields | 10.1, 10.2 | | |
| Wire the automatic store rollout halt and symbol upload, and check each AI feature against the stores' AI rules (Appendix J) | 11.2, 11.4 | | |
| Draft the ladder and the two interview exercises, and start the know-how capture (Appendix L) | 13.4, 13.6, 13.7, 13.2 | | |

**Day 60 checkpoint:** compare the first-try spec pass rate, caught and missed breaking changes, main-branch breaks, and runner minutes per merged change with the Day 30 baseline. Report exceptions to the sponsor (Play 14.2).

## Days 61 to 90: Release Evidence, Measures, and the Next Programs

| Item | Plays | Owner | Done by |
|---|---|---|---|
| **Go/no-go bundle:** define the bundle for the top tier, and have the pipeline assemble it and an agent draft the recommendation (Appendix C) | 7.1, 7.7 | | |
| Add AI signals to the rollback triggers, and version code with AI configuration (Appendix H) | 8.2 | | |
| Add the migration check, the flag registration rule, and synthetic journeys for the core flows | 8.6, 8.3, 8.5 | | |
| **Split stability measures:** publish change failure rate and recovery time by author type and kind of change | 8.7 | | |
| **Unit costs:** measure CI minutes, tokens per request, and spend per seat, and build the forecast (Appendix G) | 4.5 | | |
| Set cost circuit breakers, and draft the first compliance pattern with privacy and legal | 9.9, 9.16 | | |
| Run the exit criteria on every AI pilot | 4.9 | | |
| Run the first retrospective that ends in checks and evaluation cases, and hand release-note drafting to an agent | 7.4, 7.10 | | |
| Turn on merge queues for critical-path repositories, and review the audit log for agent merges or approvals | 6.3, 6.8 | | |
| Publish the intake tiers, and run a pre-mortem on the next top-tier program | 2.10, 2.11 | | |
| Compute the dependency chain for the top programs, and show it at the steering meeting | 3.9 | | |
| Move the steering meeting to asks only, and publish the first scorecard (Appendix K) | 5.9, 5.8 | | |
| Add signing and provenance with agent identities to one release, and check that no agent can reach signing keys or store accounts | 12.7, 12.10 | | |
| Keep earlier web assets after deploys, and record deploys, flag changes, and AI configuration releases as events | 10.4, 10.10 | | |
| Draft the API version and deprecation policy, and the tenant ring and preview plan | 10.9, 10.8 | | |
| Add size budgets, sandbox purchase tests, and contract tests for supported app versions | 11.5, 11.6, 11.3 | | |
| Write the forced-upgrade rule, and put the train's cut dates on the launch calendar | 11.13, 11.12 | | |
| Hold coaching conversations with the people whose tasks moved most, and review on-call load | 13.10, 13.13 | | |
| Extend the four gates to the next programs | 14.7 | | |
| Present the first readout: stage waits, AI and build cost per delivered change, and split stability, with the next wait to remove | 14.1 | | |

**Day 90 checkpoint:** move the rollout's activities into the weekly, monthly, and quarterly rhythm, each with an owner on a shared calendar (Play 14.8, and Appendix K, Part 9). Pick the next wait to remove from the readout.

## Measures to Compare at Each Checkpoint

| Measure | Day 30 baseline | Day 60 | Day 90 | Plays |
|---|---|---|---|---|
| Longest wait from request to customers | | | | 1.3 |
| Corrections in AI-drafted reports | | | | 1.8 |
| First-try spec pass rate | | | | 2.1 |
| Breaking changes caught and missed | | | | 3.1 |
| Runner minutes per merged change, by author type | | | | 4.1 |
| Main-branch breaks | | | | 6.3 |
| Change failure rate and recovery time, by author type and kind | | | | 8.7 |
| Evaluation pass rate for AI features | | | | 9.3 |
| AI and build cost per delivered change | | | | 4.5 |

Appendix N gives the sdlc-squad skills that many of these rows use, by play.
