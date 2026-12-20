# Staged Rollout and Rollback Runbook

From *The AI-Native Technical Program Manager's Field Manual*, Appendix H.

Use this runbook for every web, SaaS, and API release, and for every AI configuration release. The pipeline promotes stage by stage on signals people chose in advance, an agent watches each stage against the previous release, and automatic rollback runs on the thresholds below. The person named in [Appendix E](../program/decision-rights.md) makes any call outside the thresholds. Client apps follow [Appendix J](client-release-store-submission-and-hotfix-checklist.md). See Chapters 12 and 14.

## Part 1: Before the Rollout

- [ ] Code and AI configuration each have a version, and the release record names the pair that's live now and the last pair that ran within its limits (Plays 12.3 and 13.1).
- [ ] The rollback was tested in staging, and the result is in the evidence bundle, for every top-tier release (Play 12.3).
- [ ] Every new flag has an owner, a purpose, and a removal date (Play 12.4).
- [ ] Every migration is split into expand, migrate, and contract steps, with the code off the old column at least one release before the drop, and the pull request states the migration order and what a rollback doesn't undo (Play 12.7).
- [ ] A change that spans services has a release plan with the deploy order, the compatibility at each step, and the rollback order. To add a field or a call, deploy the service that provides it first. To remove one, move every user off it first, and remove it last. For a new event, the consumers go out before anyone sends it. The new behavior turns on by flag only after every step is out (Play 14.6).
- [ ] An agent-rewritten service has run on shadow traffic, with side effects switched off, and a person has explained every difference (Play 12.5).
- [ ] Alerts exist for slow answers as well as failed ones, and the switch to the fallback model works on both (Plays 11.4 and 12.3).
- [ ] Web assets have content-hashed names, the last three releases' assets (a starting point) stay available, and the server accepts the previous page version (Play 14.4).
- [ ] The drain wait covers the 99th percentile of AI session length, and each AI request has an ID so a retry can resume (Play 14.7).
- [ ] Each region the rollout will reach has an approved entry in the region table ([Appendix D](../policy/privacy-security-and-ai-compliance-intake-matrix.md), Part 6; Play 14.5).
- [ ] Enterprise tenants have had their preview window, and each tenant's AI feature switch matches its contract (Play 14.10).

## Part 2: Stages (Plays 12.1, 14.5, and 14.10)

| Stage | Who it reaches | Time at stage (per tier) | Promote when | Approver |
|---|---|---|---|---|
| 1 | Internal users | | | |
| 2 | Opted-in first group | | | |
| 3 | [region or share of traffic] | | | |
| 4 | Enterprise tenants, after their preview window | | | |
| 5 | All | | | |

## Part 3: Signals at Every Stage (Plays 12.1, 12.3, 12.6, and 14.7)

Compare each signal with the previous release on the same stage.

| Signal | Limit for promotion | Automatic rollback trigger | Source |
|---|---|---|---|
| Error rate | | | |
| Latency at [percentile] | | | |
| Share of AI answers rated bad, including internal one-step reports | | | |
| Refusal rate | | | |
| Guardrail trigger rate | | | |
| Response length | | | |
| Cost per request (Play 11.2) | | | |
| Evaluation scores on a sample of live requests | | | |
| Synthetic journeys, including AI journeys (Play 12.6) | All pass | Any failure stops the rollout | |
| Interrupted streams per deploy (Play 14.7) | | | |
| Provider error and latency rate, per region (Play 14.5) | | | |

**Synthetic AI journeys** check what must hold every time: the answer has the required structure, cites a source where it should, refuses what it must refuse, and stays under the latency and cost limits.

## Part 4: Agent Watching (Play 11.14)

- **What the agent may do on its own:** watch each stage, compare the signals with the baseline, page the release manager with a summary, and [pause the rollout when a signal crosses a set threshold].
- **What needs a person:** promotion outside the limits, any rollback not triggered automatically, and any change to the limits.

## Part 5: Rollback

1. The trigger fires, or the named person calls it ([Appendix E](../program/decision-rights.md)).
2. Roll back the part that changed, the code or the AI configuration. When both changed, or the cause isn't clear, return to the last good pair in the release record (Play 12.3).
3. For an AI feature causing harm, turn it off with its switch first (Plays 12.9 and 15.1).
4. Say it plainly:

   > "We're rolling back [the code, the AI configuration, or both] now, to [last good version or pair]. The trigger was [signal] at [value]. We'll find the cause after customers are back on the good version. [Owner] leads the investigation, and the timeline draft goes out within [hours]."

5. Confirm the signals return to the baseline, and note what the rollback didn't undo, such as a completed migration step.
6. Open the retrospective. Each finding becomes a check, a gate, or an evaluation case (Play 11.8).

## Part 6: AI Incident Severity (Play 12.9)

| AI failure | Harm and reach | Severity | Who is paged | First action |
|---|---|---|---|---|
| Wrong answers at scale | | | | |
| Harmful or offensive output | | | | |
| Data leaked in answers | | | | Turn off the feature (Play 15.1) |
| An agent taking an action it shouldn't | | | | |

**May turn an AI feature off without a meeting:** [named people, per feature]. User reports of harmful answers from the product and from support go into the same intake as other incidents.

## Part 7: During an Incident (Play 14.12)

The pipeline, the flag system, and the AI configuration pipeline emit a change event for every deploy, flag change, and AI configuration release, with the service, version, author type, tenants, and regions.

- **Prompt:** "Here are the change events from [start] to [end] and the affected services and tenants. List the changes in the window, ranked by overlap with the affected services and tenants, with the event for each. Don't name a cause."
- The engineer on call confirms before acting on the list.

## Part 8: Weekly Release Health (Plays 12.4 and 12.8)

| Measure | Agent changes | People's changes | Code | AI configuration | Infrastructure |
|---|---|---|---|---|---|
| Changes | | | | | |
| Change failure rate | | | | | |
| Time to recover | | | | | |

Use the last 13 weeks, and show the number of changes and failures next to each rate. Compare two columns only when each has at least 100 changes and 10 failures (a starting point).

Flags past their removal date, by owner: [list]. When a flag has stayed at one state for the agreed time, an agent opens the removal change and the owner reviews it.

## Part 9: Cutover Runbook (Play 14.9)

Use it when a release can't go out in stages, such as a quarterly core release, a data move, or the switch to a new system.

**System:** [name] · **Window:** [start] to [end] · **Decides go or turn back:** [name], reachable at [number] · **Last time to turn back:** [time the business opens, minus the restore time, minus one hour]

**Before the window**

- [ ] Rehearsed in full on a copy with real data volumes, with the time written down for every step
- [ ] Restore from backup rehearsed and timed, since it sets the last time to turn back
- [ ] Recorded requests ready to replay, with the old system's answers saved
- [ ] Every team and vendor in the runbook has a named person awake, with a phone number someone has tested
- [ ] Agents paused on every system in the runbook, and merges held
- [ ] Customers, support, and the change board told the window and what they'll see

| Time | Step | Who | Rehearsal took | Done at | Stop if |
|---|---|---|---|---|---|
| | Pause agents and hold writes | | | | |
| | Back up, and prove the restore on one table | | | | |
| | Install or move | | | | |
| | Replay requests and compare with the old answers | | | | |
| | **Go or turn back** | | | | |
| | Release held writes in batches | | | | |
| | Open, and watch by the hour | | | | |

**Prompt for the comparison:** "Here are the same requests answered by the old system and the new one. Group the pairs that differ by cause, with the count and three examples for each. Put every pair you can't explain in a group called 'unexplained.' Don't say whether to go ahead."

**Afterward:** record how long each step really took, put the differences from the rehearsal in the next runbook, and turn agents back on one system at a time.

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for the rollout ladder, rollback triggers per guardrail, SLOs with burn-rate alerts, migration order in pull request descriptions, the merge order and deploy plan, and the postmortem (Plays 12.1, 12.3, 12.7, 12.9, and 14.6).
