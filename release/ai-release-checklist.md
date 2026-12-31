# AI Release Checklist: Evaluation Gates, Model Pins, and Retirement Plans

From *The AI-Native Technical Program Manager's Field Manual*, Appendix I.

Use this checklist for every AI feature, at launch and at every later change to its prompts, model, generation settings, or retrieval data. Each of those changes is a release. The pipeline runs the evaluation set, and AI sessions compare versions and group differences and feedback, while the feature owner and the people who score samples decide what the results mean. Add the results to the evidence bundle in [Appendix C](launch-readiness-and-go-no-go-scorecard.md). See Chapter 13 for the release plays, and Chapters 5, 10, 11, and 12 for the program plays around an AI feature.

## Part 1: Feature Record (Plays 5.8, 13.1, and 13.4)

| Field | Entry |
|---|---|
| Feature and owner | |
| AI configuration file and version | [prompts, exact model version, generation settings, retrieval settings] |
| Primary model, pinned to a dated or numbered version | |
| Fallback model and its latest scores | |
| Retrieval index version | |
| Retrieval sources, each with the team that maintains it and its refresh schedule | |
| Model retirement date, or the notice policy the provider publishes | |
| Date the owner last checked which models the provider is retiring | |
| Evaluation thresholds, by category (Play 11.9) | |

## Part 2: Choosing the Model (Play 13.7)

Rule out models on terms first, then test three to five on your own evaluation set. Choose the cheapest one that passes every category, and make the highest-scoring one from another provider the fallback.

| Model, exact version | Terms allow it? (region, training, retention, notice) | Result per category, with counts | Cost per conversation at real token counts | Time for the slowest 1 in 20 | Decision |
|---|---|---|---|---|---|
| | | | | | |

**Signed by the product owner:** [name, date] · **Look again on:** [date, six months as a starting point]

## Part 3: Every Change (Plays 13.1 to 13.4)

- [ ] The change went through a pull request and the pipeline. Nobody edited a prompt in a production console.
- [ ] The configuration has a new version number, and request logs record it.
- [ ] The configuration pins each model name to a dated or numbered version, and the build fails on any name without one.
- [ ] The evaluation set ran three times per case, with the majority taken, and every category is at or above its threshold, with counts shown.
- [ ] The feature refused each must-refuse case.
- [ ] The team compared the new version with the live one case by case. The cases that got worse minus the cases that got better is no more than twice the square root of the two added together (a starting point).
- [ ] No category with fewer than 50 cases counted as a gate, and in those categories two people read every changed answer.
- [ ] This month, reviewers scored 100 recent questions the team hasn't worked on, and the score is within about six points of the set's (a starting point).
- [ ] Where a model scores the answers, its scores match a sample scored by people, rechecked after any change to the scoring model.
- [ ] The fallback ran on the same set, and the record shows its scores next to the primary's.
- [ ] Cost per request or per conversation is within its limit, in the unit the spec names (Play 11.2).
- [ ] **A new model or a major prompt change:** it ran in shadow on live requests on a model approved for that data (Play 5.11), with side effects off. The feature owner explained every large difference before any user saw its answers.

## Part 4: The Evaluation Set (Plays 6.7, 10.3, 11.8, 12.2, and 13.2)

| Category | Cases | Source | How each case is scored | Threshold | Last reviewed |
|---|---|---|---|---|---|
| Common cases | | Real requests, personal data removed | | | |
| Known hard cases | | | | | |
| Past failures (Play 11.8) | | Retrospectives and incidents | | | |
| Inputs it must refuse | | | | | |
| Successful red-team attacks (Play 11.3) | | | | | |
| Each supported language | | | | | |
| Each major retrieval source (Play 5.8) | | | | | |
| Failures from any group of customers that got worse results (Play 10.3) | | | | | |
| Structure of AI fields in API responses (Play 14.2) | | | Exact check | | |
| Design-partner failures (Play 12.2) | | | | | |
| Worst-scored live requests from drift monitoring (Play 13.5) | | | | | |

**Reviewer time** (Play 6.7): [names, hours agreed with each expert's manager, and dates tied to the evaluation milestones]. Review and grow the set each month.

## Part 5: Before Launch (Plays 10.3 to 10.5, 11.3, 11.4, 11.6, 11.9, and 12.2)

- [ ] The evaluation results meet the thresholds set at the start of the program. Launch dates stayed ranges until the results met the thresholds, and nobody lowered a threshold to meet a date.
- [ ] The report shows results per customer group with counts, and every gap has a cause and a decision (Play 10.3).
- [ ] The capacity test ran at twice the peak against the provider's limits, and the test failed and slowed each dependency on purpose (Play 11.4).
- [ ] The red-team exercise covered the pre-mortem, the threat model, and the OWASP lists for LLM applications and, where the feature takes actions, for agentic applications. Each finding has an owner, and the team fixed it or formally accepted it, and each successful attack is in the evaluation set.
- [ ] The design-partner beta ran with written terms for data use and reporting, and each confirmed failure is in the evaluation set.
- [ ] Every claim in the launch copy, the sales deck, and the in-product text matches the evaluation summary. The product tells users answers can be wrong and gives them a way to report one.
- [ ] The compliance pattern sign-off is in writing ([Appendix D](../policy/privacy-security-and-ai-compliance-intake-matrix.md), Part 3).
- [ ] Each regulatory obligation for the launch markets has its evidence ([Appendix D](../policy/privacy-security-and-ai-compliance-intake-matrix.md), Part 8).
- [ ] The team set and tested the token and cost circuit breakers ([Appendix G](../program/ci-and-ai-cost-worksheet.md), Part 5).

## Part 6: After Launch (Plays 13.5 and 13.6)

| Measure, from a daily sample of live requests | Limit | Alert to |
|---|---|---|
| Evaluation rubric score | | Feature owner |
| Refusal rate | | Feature owner |
| Response length | | Feature owner |
| User ratings | | Feature owner |
| Share of an account's daily cost limit | | Feature owner and finance |

Chart each measure as a seven-day average, and alert when the average passes its limit, since one day's sample swings on its own. When drift has no release behind it, check the retrieval index changes and the provider's notices first.

## Part 7: Model Retirement Plan (Play 13.4)

Fill the dates in from the bottom up, starting from the provider's date.

| Step | Owner | Date |
|---|---|---|
| Notice received, with the date in the dependency table (Play 5.7) | | |
| Evaluation set run on the successor, within a week | | |
| Prompts adjusted, and the set passes by category | | |
| Shadow run on live requests (Play 13.3) | | |
| Fix what the shadow run finds, and rerun the evaluation gate | | |
| Customer notice sent, with the results from the shadow run (Play 11.14) | | |
| Switch through the rollout stages ([Appendix H](staged-rollout-and-rollback-runbook.md)), finished at least two weeks early (a starting point) | | |
| Provider's retirement date | | |

Between retirements, test the switch to the fallback in staging every quarter, and check the provider's page every month.

## Prompts

- **Shadow differences (Play 13.3):** "Here are the current and new versions' answers to the same requests, with their scores. Group the largest differences by cause, with three examples each. Don't say which version is better."
- **Partner feedback (Play 12.2):** "Group this beta feedback by theme. For each theme, give the count and verbatim quotes with links to each report. Label each theme as signal or anecdote."
- **Evaluation summary for marketing (Play 11.6):** "Using only these evaluation results, write a plain-language summary of what the feature does well, where it fails, and what it refuses. Quote the score for each statement."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for the threat model, feedback themes, and the privacy review (Plays 10.4, 10.5, 11.3, and 12.2). The kit has no skill for evaluation sets or scoring, so those stay with your own pipeline and reviewers.
