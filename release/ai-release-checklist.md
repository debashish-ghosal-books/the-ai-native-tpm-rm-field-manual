# AI Release Checklist: Evaluation Gates, Model Pins, and Retirement Plans

From *The AI-Native Technical Program Manager's Field Manual*, Appendix I.

Use this checklist for every AI feature, at launch and at every later change to its prompts, model, generation settings, or retrieval data. Each of those changes is a release. Agents run the evaluation set, compare versions, and group differences and feedback, while the feature owner and the people who score samples decide what the results mean. Add the results to the evidence bundle in Appendix C. See Chapter 9.

## Part 1: Feature Record (Plays 9.2, 9.7, 9.12, and 9.14)

| Field | Entry |
|---|---|
| Feature and owner | |
| AI configuration file and version | [prompts, exact model version, generation settings, retrieval settings] |
| Primary model, pinned to a dated or numbered version | |
| Fallback model and its latest scores | |
| Retrieval index version | |
| Retrieval sources, each with its owning team and refresh schedule | |
| Model retirement date, or the provider's notice policy | |
| Date the owner last checked the provider's deprecation page | |
| Evaluation thresholds, by category (Play 9.13) | |

## Part 2: Every Change (Plays 9.2, 9.3, 9.5, and 9.7)

- [ ] The change went through a pull request and the pipeline. Nobody edited a prompt in a production console.
- [ ] The configuration has a new version number, and request logs record it.
- [ ] Every model name is pinned to a dated or numbered version, and the build failed on any that weren't.
- [ ] The evaluation set ran, and no category dropped below its threshold or below the current release. The gate checks each category, not just the average.
- [ ] Where a model scores the answers, its scores match a sample scored by people, rechecked after any change to the scoring model.
- [ ] The fallback ran on the same set, and its scores are recorded next to the primary's.
- [ ] Cost per request is within its limit (Play 7.2).
- [ ] **A new model or a major prompt change:** it ran in shadow on live requests with side effects off, and the feature owner explained every large difference before any user saw its answers.

## Part 3: The Evaluation Set (Plays 7.4, 9.3, 9.4, and 9.11)

| Category | Cases | Source | How each case is scored | Threshold | Last reviewed |
|---|---|---|---|---|---|
| Common cases | | Real requests, personal data removed | | | |
| Known hard cases | | | | | |
| Past failures (Play 7.4) | | Retrospectives and incidents | | | |
| Inputs it must refuse | | | | | |
| Successful red-team attacks (Play 9.6) | | | | | |
| Each supported language (Play 2.9) | | | | | |
| Each major retrieval source (Play 9.12) | | | | | |
| Structure of AI fields in API responses (Play 10.2) | | | Exact check | | |
| Design-partner failures (Play 9.11) | | | | | |
| Worst-scored live requests from drift monitoring (Play 9.8) | | | | | |

**Reviewer time** (Play 9.4): [names, hours agreed with each expert's manager, and dates tied to the evaluation milestones]. Review and grow the set each month.

## Part 4: Before Launch (Plays 9.6, 9.11, 9.13, 9.15, 9.16, and 9.17)

- [ ] The evaluation results meet the thresholds set at the start of the program. Dates stayed ranges until they did, and the bar wasn't quietly lowered.
- [ ] The red-team exercise covered the pre-mortem, the threat model, and the OWASP list. Every finding has an owner and is fixed or formally accepted, and each successful attack is in the evaluation set.
- [ ] The design-partner beta ran with written terms for data use and reporting, and each confirmed failure is in the evaluation set.
- [ ] Every claim in the launch copy, the sales deck, and the in-product text matches the evaluation summary. The product tells users answers can be wrong and gives them a way to report one.
- [ ] The compliance pattern sign-off is written (Appendix D, Part 3).
- [ ] Each regulatory obligation for the launch markets has its evidence (Appendix D, Part 8).
- [ ] The token and cost circuit breakers are set and tested (Appendix G, Part 5).

## Part 5: After Launch (Plays 9.8 and 9.9)

| Measure, from a daily sample of live requests | Limit | Alert to |
|---|---|---|
| Evaluation rubric score | | Feature owner |
| Refusal rate | | Feature owner |
| Response length | | Feature owner |
| User ratings | | Feature owner |
| Share of an account's daily cost limit | | Feature owner and finance |

Alert when a measure stays past its limit for more than a day. When drift has no release behind it, check the retrieval index changes and the provider's notices first.

## Part 6: Model Retirement Plan (Plays 9.7 and 9.14)

| Step | Owner | Date |
|---|---|---|
| Successor model appears; run the evaluation set on it | | |
| Adjust the prompts, and keep the successor ready as the fallback | | |
| Plan the switch as a release with rollout stages (Appendix H) | | |
| Send the customer notice (Play 7.11) | | |
| Switch, well before the retirement date | | |
| Test the switch to the fallback in staging, every quarter | | |

## Prompts

- **Shadow differences (Play 9.5):** "Here are the current and new versions' answers to the same requests, with their scores. Group the largest differences by cause, with three examples each. Don't say which version is better."
- **Partner feedback (Play 9.11):** "Group this beta feedback by theme. For each theme, give the count and verbatim quotes with links to each report. Label each theme as signal or anecdote."
- **Evaluation summary for marketing (Play 9.15):** "Using only these evaluation results, write a plain-language summary of what the feature does well, where it fails, and what it refuses. Quote the score for each statement."

Appendix N gives the sdlc-squad skills for the threat model, feedback themes, and the privacy review (Plays 9.6, 9.11, 9.16, and 9.17). The kit has no skill for evaluation sets or scoring, so those stay with your own pipeline and reviewers.
