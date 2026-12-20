# 90-Day Rollout Checklist

From *The AI-Native Technical Program Manager's Field Manual*, Appendix M.

This is the plan for one program, in the order of Play 17.6. It has fifteen rows, because a longer list doesn't get done next to real launches. Days 1 to 30 measure, Days 31 to 60 turn on three gates, and Days 61 to 90 add the release evidence, measure again, and choose what comes next. Give every row an owner and a date before Day 1, add up the hours per person, and cut rows until they fit. See Chapter 17.

## Days 1 to 30: Measure, and Change Only Who Agents Sign In As

| # | Item | Done when | Plays | Owner | Date |
|---|---|---|---|---|---|
| 1 | Pick the program, with a willing sponsor, a launch four to nine months away, and an AI feature | Sponsor has said yes in writing | 17.6 | | |
| 2 | Write the policy, three rules on half a page, and have the sponsor send it | Every team lead has it, with the date the gates turn on | 17.2 | | |
| 3 | List what each group loses, and plan the conversations | Each group has been asked, and the question about jobs is answered | 17.5 | | |
| 4 | Give every agent its own identity, owner, and permission list ([Appendix F](../policy/merge-time-and-supply-chain-policy-pack.md), Part 4) | No agent uses a person's account | 3.2, 3.6 | | |
| 5 | Take the five baselines below | All five are filled in, each with its source and count | 1.1, 2.3, 4.2, 5.1, 7.3 | | |

| Baseline | Where it comes from | Day 30 | Day 90 |
|---|---|---|---|
| Median days from request to customer, by stage | Ticket, code, and release dates for ten to twenty finished projects (Play 1.1) | | |
| Share of tracker items that match the source | The four weekly checks, over every item in scope (Play 2.3) | | |
| Specs that would pass the gate, out of the last ten | [Appendix A](../program/spec-readiness-checklist.md), scored by two people (Play 4.2) | | |
| Interface breaks last quarter | Incident and chat history (Play 5.1) | | |
| AI and build cost per merged change | Bills and change counts (Play 7.3) | | |

**Day 30 check:** nobody has been blocked by anything yet, and you can show the three longest waits.

## Days 31 to 60: Three Gates, Each Warning Before It Blocks

| # | Item | Done when | Plays | Owner | Date |
|---|---|---|---|---|---|
| 6 | Spec gate, warning only for two weeks, then blocking ([Appendix A](../program/spec-readiness-checklist.md)) | The gate answers within one working day | 4.2, 4.3 | | |
| 7 | Contracts for the dependencies on the critical path, and the contract check in the providers' pipelines ([Appendix B](../program/dependency-contract-template.md)) | A test change that breaks a field gets blocked | 5.1, 5.2 | | |
| 8 | Evaluation gate for the AI feature, with prompts and the pinned model version in one file ([Appendix I](../release/ai-release-checklist.md)) | A prompt change can't ship without passing by category | 13.1, 13.2, 13.4 | | |
| 9 | AI-drafted status report, checked against the source, in place of the old one ([Appendix K](../program/steering-committee-and-weekly-brief-templates.md)) | Two weeks side by side, then the old one stops | 2.1, 2.2 | | |
| 10 | Exceptions logged, and the list sent to the sponsor | Each exception has an end date | 17.2 | | |

**Day 60 check:** count the warnings, how many were wrong, and the exceptions. A gate whose warnings are wrong more than one time in five (a starting point) goes back to warning only until it's fixed.

## Days 61 to 90: Evidence, the Same Measures, and the Next Program

| # | Item | Done when | Plays | Owner | Date |
|---|---|---|---|---|---|
| 11 | Evidence bundle for top-tier releases, assembled by the pipeline ([Appendix C](../release/launch-readiness-and-go-no-go-scorecard.md)) | One go/no-go has been decided from the bundle alone | 11.1, 11.11 | | |
| 12 | Rollback tested for code and for AI configuration ([Appendix H](../release/staged-rollout-and-rollback-runbook.md)) | Both restored in staging, with the time written down | 12.3 | | |
| 13 | The five baselines taken again, plus the first split of failures by kind of change | Day 90 column filled in, and weak numbers marked as weak | 1.1, 12.8 | | |
| 14 | Readout to the executives: what moved, what didn't, and the next wait to remove ([Appendix K](../program/steering-committee-and-weekly-brief-templates.md), Part 7) | They chose the next program and the next wait | 17.1 | | |
| 15 | Calendar for the weekly, monthly, and quarterly rhythm ([Appendix K](../program/steering-committee-and-weekly-brief-templates.md), Part 9) | Every item has an owner, and the rollout meeting is cancelled | 17.7 | | |

## What to Add Next, by the Wait You Want to Remove

Pick one line after Day 90, for this program or the next one. Company-wide platform work gets its own plan and its own owner, and shouldn't ride on one program.

| If the longest wait or the worst surprise is | Add | Plays |
|---|---|---|
| Requests sit before anyone decides | Intake tiers, business case, experiments with an end date | 4.10 to 4.12 |
| Two teams build things that conflict | Weekly conflict check, decision records, interface registry | 4.5, 4.8, 5.9 |
| Dates slip without warning | Weekly forecast from finished items, leading signals, critical path | 6.2 to 6.4 |
| Finished code waits for review or for a machine | Limit on open agent changes, merge queue, retry cap, priority lanes | 8.3, 8.4, 8.7, 8.8 |
| Approvals take longer than the work | Standard changes approved in advance, compliance patterns, AI vendor intake | 5.12, 10.4, 11.12 |
| Releases depend on one person's steps | Release steps as code, capture of know-how | 8.9, 16.1 |
| Customers find the problems first | Staged rollout on AI signals, synthetic checks, drift watch | 12.1, 12.6, 13.5 |
| AI bills surprise finance | Forecast at completion, cost limits, tool and seat review | 7.2, 7.4, 13.6 |
| A security review found agents with too much access | Package proxy, short-lived credentials, split of agents that read outside text, signed builds | 9.1, 9.4, 9.5, 9.7 |
| A model is being retired | Retirement plan, model comparison, shadow run | 13.3, 13.4, 13.7 |
| Partners or their agents break on your API | Specification diff, published structure for AI fields, deprecation policy | 14.1 to 14.3, 14.11 |
| App releases can't be fixed fast | Server switches, rollout halt from the pipeline, forced-upgrade rule | 15.1, 15.2, 15.13 |
| The team is tired, or good people are leaving | Ladder, coaching, on-call protection | 16.3, 16.5, 16.6 |

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) lists the plays that also have an sdlc-squad setup.
