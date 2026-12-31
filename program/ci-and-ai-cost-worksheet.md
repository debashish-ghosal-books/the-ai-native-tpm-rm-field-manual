# CI and AI Cost Worksheet

From *The AI-Native Technical Program Manager's Field Manual*, Appendix G.

Use this worksheet to measure the cost per unit of work of your builds and of your AI features and tools. The demand forecast and the decision on what to keep both depend on those numbers. Do the arithmetic in a spreadsheet from the exports, and use an AI session only to explain the finished numbers. Every number in the worksheet comes from your own systems. See Chapter 7, and Plays 11.2 and 13.6 for cost limits on AI features.

## Part 1: Unit Costs, Measured Last Quarter (Plays 7.1 and 8.5)

| Unit cost | People | Agents | Source |
|---|---|---|---|
| Runner minutes per merged change | | | CI run history |
| Build reruns per change | | | CI run history |
| Failed runs per merged change | | | CI run history |
| Runner and storage cost per merged change (Play 8.6) | | | Cloud bill |
| Integration environment cost per merged change | | | Cloud bill |
| Model cost per request or per conversation, for each AI feature (tokens times the price per token) | n/a | n/a | Feature logs and the provider's price list |
| Cost per seat or per agent, for each AI tool | | | Invoices and admin reports |

## Part 2: Annual Forecast (Play 7.1)

| Demand | Unit cost | Low volume | Expected volume | High volume | Low cost | Expected cost | High cost | Assumptions |
|---|---|---|---|---|---|---|---|---|
| CI for people's changes | | | | | | | | |
| CI for agent changes | | | | | | | | |
| Model calls for [AI feature] | | | | | | | | |
| Seats for [AI tool] | | | | | | | | |
| **Total** | | | | | | | | |

Show the assumptions next to the numbers. Each quarter, compare the forecast with actual costs and update the unit costs as models and prices change.

**Monthly forecast at completion** (Play 7.1)

| Line | Baseline | Spent to date | Forecast at completion | How it's computed | Over baseline by | Cause |
|---|---|---|---|---|---|---|
| People and fixed costs | | | | Baseline divided by (planned cost of the finished work / cost so far) | | |
| Usage, this month | | | | Spent to date, plus the last 14 days' daily rate times the days left | | |
| Reserve for usage, released by [name] | | | | High case minus expected case in Part 2, for the lines that grow with use | | |

At 50% of the usage budget, [find the cause]; at 80%, [move routine calls to a smaller model]; at 100%, [the sponsor approves more, or a cap applies].

## Part 3: Runner Capacity and Retention (Plays 8.5 and 8.6)

| Setting | Value | Owner |
|---|---|---|
| Priority classes | 1: release and hotfix · 2: people's changes · 3: agent changes | |
| Concurrency quota per agent identity | | |
| Concurrency quota per team | | |
| Retry cap for agent identities | [consecutive failures on one job, three as a starting point] | |
| Autoscaling limit for agent peaks | [from build starts per hour by author type] | |
| Scarce runners reserved for classes 1 and 2 | [such as macOS and console SDK machines] | |
| Retention for artifacts from agent builds that never merged | | |
| Retention for release artifacts | [until audits no longer need them] | |

Each day, watch the queue wait time for release builds. Each week, review the changes with the most reruns, and the quarantined tests with their owners and fix dates.

## Part 4: Model Routing for PMO Tasks (Play 7.1)

Test whether a smaller, cheaper model passes your bar on routine PMO prompts before paying for a larger model on every run.

| Task | Approved examples kept | Small model passes? | Large model passes? | Model chosen and version | Date tested |
|---|---|---|---|---|---|
| Status summary | | | | | |
| Conflict check across PRDs | | | | | |
| [task] | | | | | |

Keep ten to twenty past inputs with outputs a person approved (a starting point). Rerun the test when the provider updates a model or the task changes.

## Part 5: AI Feature Cost Limits (Plays 11.2 and 13.6)

| Feature | Cost per request limit (from margin) | Tokens per request limit | Per user per day | Per account per day | What happens at each limit | Alert share of daily limit |
|---|---|---|---|---|---|---|
| | | | | | | |

Enforce the limits in your own service instead of relying on the provider's console. Test what happens at each limit, such as a shorter answer, a smaller model that passes the same checks, a queue, or a clear message.

## Part 6: AI Tool Seats and Duplicates (Play 7.2)

| Tool | Seats paid | Active seats | Unused seats (no use in [days]) | Cost per active user | Waiting list | Overlaps with |
|---|---|---|---|---|---|---|
| | | | | | | |

Tell the holder before reclaiming a seat. Don't rank people by their AI use, because a ranking by use rewards how much people use the tools and says nothing about what they deliver.

## Part 7: Keep, Fix, or Stop (Plays 7.3 and 7.4)

**Before launch**, for each AI project at the quarterly review:

| Project | Meets its evaluation threshold? | Named production owner? | Cost per request fits the margin? | Data approved by security and privacy? | Still better than the non-AI option? | Same "no" twice in a row? | Decision |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

**After launch**, for each AI feature on its decision date:

| Feature | Measure | Baseline | Target | Result (against the holdout where traffic allows) | Cost per request against plan | Decision: keep, fix, or remove | Owner |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

## Part 8: Debt Reserve (Optional)

The reserve is the share of each team's capacity set aside for cleanup, such as old flags and flaky tests.

| Team | Debt measures tracked | Trend this quarter | Reserved share of capacity | Debt items on the critical path, with owner and date |
|---|---|---|---|---|
| | | | | |

## Prompts

- **Forecast explanation (Play 7.1):** "Here is the finished cost forecast with its assumptions. Explain what drives the low and high cases in plain language. Use only the numbers in the sheet, and don't compute new ones."
- **Duplicate initiatives (Play 7.2):** "Here are the problem statements of our AI initiatives. Group the ones that address the same problem, quoting the statements behind each group. Don't recommend which to keep."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for Plays 7.2, 7.4, and 8.5. They rank flaky tests and toil, cluster requests, and define measures with a dated decision rule.
