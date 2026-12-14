# CI and AI Cost Worksheet

From *The AI-Native Technical Program Manager's Field Manual*, Appendix G.

Use this worksheet to measure what builds, AI features, and AI tools cost per unit of work, to forecast demand, and to decide what to keep. Do the arithmetic in a spreadsheet from the exports, and let an AI session write the explanation from the finished numbers, never compute them. Every number below comes from your own systems. See Chapter 4, and Plays 7.2 and 9.9 for cost limits on AI features.

## Part 1: Unit Costs, Measured Last Quarter (Plays 4.1 and 4.5)

| Unit cost | People | Agents | Source |
|---|---|---|---|
| Runner minutes per merged change | | | CI run history |
| Build reruns per change | | | CI run history |
| Failed runs per merged change | | | CI run history |
| Runner and storage cost per merged change (Play 4.4) | | | Cloud bill |
| Integration environment cost per merged change (Play 6.6) | | | Cloud bill |
| Tokens per request, for each AI feature | n/a | n/a | Feature logs |
| Spend per seat or per agent, for each AI tool | | | Invoices and admin reports |

## Part 2: Annual Forecast (Play 4.5)

| Demand | Unit cost | Low volume | High volume | Low cost | High cost | Assumptions |
|---|---|---|---|---|---|---|
| CI for people's changes | | | | | | |
| CI for agent changes | | | | | | |
| Tokens for [AI feature] | | | | | | |
| Seats for [AI tool] | | | | | | |
| **Total** | | | | | | |

Show the assumptions next to the numbers, compare the forecast with actual spend each quarter, and update the unit costs as models and prices change.

## Part 3: Runner Capacity and Retention (Plays 4.1, 4.2, and 4.4)

| Setting | Value | Owner |
|---|---|---|
| Priority classes | 1: release and hotfix · 2: people's changes · 3: agent changes | |
| Concurrency quota per agent identity | | |
| Concurrency quota per team | | |
| Retry cap for agent identities | [consecutive failures on one job, three as a starting point] | |
| Autoscaling limit for agent peaks | [from build starts per hour by author type] | |
| Scarce runners reserved for classes 1 and 2 | [such as macOS and console SDK machines] | |
| Retention for artifacts from agent builds that never merged | | |
| Retention for release artifacts | [as long as audits need them] | |

**Watch each day:** queue wait time for release builds. **Review each week:** the changes with the most reruns, and the quarantined tests with their owners and fix dates.

## Part 4: Model Routing for PMO Tasks (Play 4.3)

| Task | Approved examples kept | Small model passes? | Large model passes? | Model chosen and version | Date tested |
|---|---|---|---|---|---|
| Status summary | | | | | |
| Conflict check across PRDs | | | | | |
| [task] | | | | | |

Keep ten to twenty past inputs with outputs a person approved (a starting point). Rerun the test when the provider updates a model or the task changes.

## Part 5: AI Feature Cost Limits (Plays 7.2 and 9.9)

| Feature | Cost per request limit (from margin) | Tokens per request limit | Per user per day | Per account per day | What happens at each limit | Alert share of daily limit |
|---|---|---|---|---|---|---|
| | | | | | | |

The service enforces the limits, not the provider's console. Test what happens at each limit, such as a shorter answer, a smaller model, a queue, or a clear message.

## Part 6: AI Tool Seats and Duplicates (Plays 4.7 and 4.8)

| Tool | Seats paid | Active seats | Unused seats (no use in [days]) | Cost per active user | Waiting list | Overlaps with |
|---|---|---|---|---|---|---|
| | | | | | | |

Tell the holder before reclaiming a seat. Don't rank people by their AI use, because that rewards activity over results.

## Part 7: Keep, Fix, or Stop (Plays 4.9 and 4.10)

**Before launch**, for each AI project at the quarterly review:

| Project | Meets its evaluation threshold? | Named production owner? | Cost per request fits the margin? | Data approved by security and privacy? | Same question failed at two reviews in a row? | Decision |
|---|---|---|---|---|---|---|
| | | | | | | |

**After launch**, for each AI feature on its decision date:

| Feature | Measure | Baseline | Target | Result (against the holdout where traffic allows) | Cost per request against plan | Decision: keep, fix, or remove | Owner |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Part 8: Debt Reserve (Play 4.11)

| Team | Debt measures tracked | Trend this quarter | Reserved share of capacity | Debt items on the critical path, with owner and date |
|---|---|---|---|---|
| | | | | |

## Prompts

- **Forecast explanation (Play 4.5):** "Here is the finished cost forecast with its assumptions. Explain what drives the low and high cases in plain language. Use only the numbers in the sheet, and don't compute new ones."
- **Duplicate initiatives (Play 4.7):** "Here are the problem statements of our AI initiatives. Group the ones that address the same problem, quoting the statements behind each group. Don't recommend which to keep."

Appendix N gives the sdlc-squad skills for ranking flaky tests and toil, clustering requests, defining measures with a dated decision rule, and planning a sprint with a debt buffer (Plays 4.1, 4.7, 4.10, and 4.11).
