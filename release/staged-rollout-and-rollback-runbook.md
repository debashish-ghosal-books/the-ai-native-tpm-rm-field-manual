# Staged Rollout and Rollback Runbook

From *The AI-Native Technical Program Manager's Field Manual*, Appendix H.

Use this runbook for every web, SaaS, and API release, and for every AI configuration release. The pipeline promotes stage by stage on signals people chose in advance, an agent watches each stage against the previous release, and automatic rollback runs on the thresholds below. The person named in Appendix E makes any call outside the thresholds. Client apps follow Appendix J. See Chapters 8 and 10.

## Part 1: Before the Rollout

- [ ] The release is versioned as code plus AI configuration, so a rollback restores the last good pair (Plays 8.2 and 9.2).
- [ ] The rollback was tested in staging, and the result is in the evidence bundle, for every top-tier release (Play 8.2).
- [ ] Every new flag has an owner, a purpose, and a removal date (Play 8.3).
- [ ] Every migration is split into expand, migrate, and contract steps, and the pull request states the migration order and what a rollback doesn't undo (Play 8.6).
- [ ] A change that spans services has a release plan with the deploy order, the compatibility at each step, and the rollback order. Producers deploy before consumers, and the new behavior turns on by flag only after every step is out (Play 10.6).
- [ ] An agent-rewritten service has run on shadow traffic, with side effects switched off, and a person has explained every difference (Play 8.4).
- [ ] Web assets have content-hashed names, the last few releases' assets stay available, and the server accepts the previous page version (Play 10.4).
- [ ] The drain wait covers the long end of normal AI session lengths, and each AI request has an ID so a retry can resume (Play 10.7).
- [ ] Each region the rollout will reach has an approved entry in the region table (Appendix D, Part 6; Play 10.5).
- [ ] Enterprise tenants have had their preview window, and each tenant's AI feature switch matches its contract (Play 10.8).

## Part 2: Stages (Plays 8.1, 10.5, and 10.8)

| Stage | Who it reaches | Time at stage (per tier) | Promote when | Approver |
|---|---|---|---|---|
| 1 | Internal users | | | |
| 2 | Opted-in first group | | | |
| 3 | [region or share of traffic] | | | |
| 4 | Enterprise tenants, after their preview window | | | |
| 5 | All | | | |

## Part 3: Signals at Every Stage (Plays 8.1, 8.2, 8.5, and 10.7)

Compare each signal with the previous release on the same stage.

| Signal | Limit for promotion | Automatic rollback trigger | Source |
|---|---|---|---|
| Error rate | | | |
| Latency at [percentile] | | | |
| Share of AI answers rated bad, including internal one-step reports | | | |
| Refusal rate | | | |
| Guardrail trigger rate | | | |
| Response length | | | |
| Cost per request (Play 7.2) | | | |
| Evaluation scores on a sample of live requests | | | |
| Synthetic journeys, including AI journeys (Play 8.5) | All pass | Any failure stops the rollout | |
| Interrupted streams per deploy (Play 10.7) | | | |
| Provider error and latency rate, per region (Play 10.5) | | | |

**Synthetic AI journeys** check what must hold every time: the answer has the required structure, cites a source where it should, refuses what it must refuse, and stays under the latency and cost limits.

## Part 4: Agent Watching (Play 7.10)

- **What the agent may do on its own:** watch each stage, compare the signals with the baseline, page the release manager with a summary, and [pause the rollout when a signal crosses a set threshold].
- **What needs a person:** promotion outside the limits, any rollback not triggered automatically, and any change to the limits.

## Part 5: Rollback

1. The trigger fires, or the named person calls it (Appendix E).
2. Roll back code and AI configuration together, to the last good pair (Play 8.2).
3. For an AI feature causing harm, turn it off with its switch first (Plays 8.9 and 11.1).
4. Say it plainly:

   > "We're rolling back [release] now, code and AI configuration together, to [last good version]. The trigger was [signal] at [value]. We'll find the cause after customers are back on the good version. [Owner] leads the investigation, and the timeline draft goes out within [hours]."

5. Confirm the signals return to the baseline, and note what the rollback didn't undo, such as a completed migration step.
6. Open the retrospective. Each finding becomes a check, a gate, or an evaluation case (Play 7.4).

## Part 6: AI Incident Severity (Play 8.9)

| AI failure | Harm and reach | Severity | Who is paged | First action |
|---|---|---|---|---|
| Wrong answers at scale | | | | |
| Harmful or offensive output | | | | |
| Data leaked in answers | | | | Turn off the feature (Play 11.1) |
| An agent taking an action it shouldn't | | | | |

**May turn an AI feature off without a meeting:** [named people, per feature]. User reports of harmful answers from the product and from support go into the same intake as other incidents.

## Part 7: During an Incident (Play 10.10)

The pipeline, the flag system, and the AI configuration pipeline emit a change event for every deploy, flag change, and AI configuration release, with the service, version, author type, tenants, and regions.

- **Prompt:** "Here are the change events from [start] to [end] and the affected services and tenants. List the changes in the window, ranked by overlap with the affected services and tenants, with the event for each. Don't name a cause."
- The engineer on call confirms before acting on the list.

## Part 8: Weekly Release Health (Plays 8.3 and 8.7)

| Measure | Agent changes | People's changes | Code | AI configuration | Infrastructure |
|---|---|---|---|---|---|
| Changes | | | | | |
| Change failure rate | | | | | |
| Time to recover | | | | | |

Flags past their removal date, by owner: [list]. When a flag has stayed at one state for the agreed time, an agent opens the removal change and the owner reviews it.

Appendix N gives the sdlc-squad skills for the rollout ladder, rollback triggers per guardrail, SLOs with burn-rate alerts, migration order in pull request descriptions, the merge order and deploy plan, and the postmortem (Plays 8.1, 8.2, 8.6, 8.9, and 10.6).
