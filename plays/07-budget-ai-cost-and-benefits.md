# Chapter 7: Budget, AI Cost, and Benefits

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 7.1: Send routine summaries to small models and hard analysis to larger ones.

**When:** once per recurring AI task, then at every model change

**Who:** TPM

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

**Skill:** [`tpm-7-1-model-size-test`](../skills/tpm-7-1-model-size-test/SKILL.md)

### Prompt

```text
Compare two outputs with an approved one. You don't know which model wrote which.

Task instructions: [paste]
Input: [paste]
Approved output: [paste]
Output A: [paste]
Output B: [paste]

For A and B separately, count:
1. items in the approved output that are missing;
2. claims with no source in the input, each quoted;
3. dates, owners or numbers that differ from the input;
4. rules in the task instructions that were broken.

Rules:
- Counts and quotes only. Don't say which is better written.
- If both are identical on a check, write SAME.
```

### Checklist

- [ ] Ten to twenty past inputs kept, with outputs a person approved
- [ ] Same inputs run on both models
- [ ] Judged on missing items and unsourced claims, not on style
- [ ] Smallest model that passes chosen, with its version and date
- [ ] Cost per run recorded for both
- [ ] Test repeated when the model or the task changes

## Play 7.2: Baseline the budget, forecast the cost at completion, and reserve for usage you can't predict.

**When:** every month, with a weekly check of usage

**Who:** PMO lead, with finance

**Schedule:** yes, once it has worked by hand

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

**Skill:** [`tpm-7-2-usage-run-rate`](../skills/tpm-7-2-usage-run-rate/SKILL.md)

### Prompt

```text
Write the budget paragraph for a sponsor. The figures are already computed, so don't change them.

Baseline, spend to date and forecast at completion, for people, fixed costs and usage: [paste]
Events this month that affected cost: [paste]
Reserve: opening amount, releases and what's left: [paste]
Decision we need, if any: [paste]

Write at most six sentences:
1. Forecast against baseline, in money and percent.
2. The part that moved it, and the event behind it, if one is on my list.
3. Usage: this month's forecast against its budget, which alert has fired, and what was done.
4. The reserve left.
5. The decision needed, with the date.

Rules:
- If no event explains a change, write "cause not known yet" and who is finding out.
- Don't use the words on track or healthy.
```

### Checklist

- [ ] People, fixed, and usage each have a baseline the sponsor approved
- [ ] Final cost forecast this month, by formula, in a spreadsheet
- [ ] Usage forecast from the last 14 days
- [ ] Alerts set at 50%, 80%, and 100%, with the action for each agreed
- [ ] Reserve has one person who can release it, and a log
- [ ] Forecast over 10% above baseline taken to steering with options

## Play 7.3: Forecast token, cloud, and CI demand in annual planning from measured unit costs.

**When:** at annual planning, then each quarter against actual spend

**Who:** PMO lead, with finance and the platform team

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

### Prompt

```text
Review my demand forecast before finance sees it.

Forecast table (demand, unit cost with its source and dates, low volume, high volume): [paste]
Assumptions: [paste]
What we actually spent last quarter: [paste]

Report:
1. Unit costs with no measured source.
2. Volumes copied from last year for something that's growing. Quote the growth from the data.
3. Costs I've left out: evaluation runs, retries, test environments, people who check answers.
4. The three assumptions that would move the total most if they were 30% wrong.
5. Three questions finance will ask, with the row that answers each one.

Rules:
- Don't correct my numbers. Don't quote prices from memory.
```

### Checklist

- [ ] Each unit cost measured last quarter, with the dates
- [ ] Low and high volume for every row
- [ ] Evaluation runs and retries counted
- [ ] Sums done in a spreadsheet
- [ ] Assumptions printed beside the total
- [ ] Forecast compared with actual spend this quarter

## Play 7.4: Find duplicate AI tools, unused seats, and overlapping initiatives across business units.

**When:** seats each month, tools and initiatives each quarter

**Who:** PMO lead

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-7-4-tools-and-seats`](../skills/tpm-7-4-tools-and-seats/SKILL.md)

### Prompt

```text
Group AI tools and initiatives that solve the same problem.

Tools (name, unit, yearly cost, problem it was bought for): [paste]
Initiatives (name, unit, owner, problem statement, stage): [paste]

For each group of two or more:
- the shared problem in one sentence;
- the words from each problem statement that show it;
- what differs, such as users, data or country;
- the question the owners need to answer together.

Rules:
- Group by problem, not by technology. Two chat assistants for different jobs aren't duplicates.
- If a problem statement is too vague to judge, list it under ASK.
- Don't pick a winner.
```

### Checklist

- [ ] Spend pulled from expenses, procurement, and single sign-on logs
- [ ] Problem statements written for every initiative
- [ ] Owners met before any merge was decided
- [ ] Each surviving initiative has one owner
- [ ] Holders asked before an unused seat was moved
- [ ] Waiting list served before any new seats were bought
- [ ] No ranking of people by how much they use AI

## Play 7.5: Review the AI portfolio each quarter, and stop projects that have no path to production.

**When:** at the quarterly portfolio review

**Who:** PMO lead

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

**Skill:** [`tpm-7-5-portfolio-page`](../skills/tpm-7-5-portfolio-page/SKILL.md)

### Prompt

```text
Prepare one portfolio page. You collect evidence. The review group decides.

Projects with their last report, evaluation results, business case and owner: [paste]
Last quarter's page: [paste]

For each project answer five questions with YES, NO or NOT KNOWN, and quote the evidence:
1. Do results meet the mark set at the start?
2. Is there a named owner who will run it in production?
3. Does cost per request fit the margin?
4. Have security and privacy approved the data?
5. Does the forecast still beat the non-AI option?

Then list:
- projects with the same NO as last quarter;
- marks that were changed after results came in;
- people or teams that more than one project needs in the same month.

Rules:
- A plan to do something is a NO today.
- NOT KNOWN counts as NO for the second quarter in a row.
```

### Checklist

- [ ] Every project past intake is on the page
- [ ] Five answers each, with evidence
- [ ] Each first NO has a fix, an owner, and a date
- [ ] Each second NO stopped the project
- [ ] Demand on shared reviewers and evaluation owners added up
- [ ] AI and non-AI projects ranked on one list, by cost of delay divided by weeks of the busiest reviewer
- [ ] New projects started only with released people and budget
- [ ] Lessons from stopped projects written down

## Play 7.6: Give every AI benefit an owner after launch, and check whether it arrived.

**When:** before launch, at 30 and 90 days, then each quarter for a year

**Who:** PMO lead, with the benefit's owner

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Draft a benefit check. The measurements are already computed.

Business case: measure, baseline, target: [paste]
Measured now, with the comparison group if there is one: [paste]
Measure that must not get worse, then and now: [paste]
Cost per request and total running cost: [paste]
Other changes since launch: [paste]

Write:
1. Target against measured, and against the non-AI option in the business case.
2. Whether the protected measure held.
3. Where the gap is, only if the data splits by type of customer or case.
4. What else could explain the result.
5. The options: keep, fix by [date], or remove, with what each one needs.

Rules:
- Without a comparison group, say the result can't be credited to the feature alone.
- Don't recommend an option.
```

### Checklist

- [ ] Benefit owner named before launch, from the business
- [ ] Baseline measured before launch
- [ ] A protected measure chosen, such as complaints or repeat calls
- [ ] Comparison group set up where traffic allows
- [ ] Checks in the calendar at 30 days, 90 days, and each quarter
- [ ] Keep, fix, or remove decided and recorded
- [ ] Work to change how staff use it planned and owned

## Play 7.7: Reserve capacity for the debt that AI-speed delivery creates, and put debt that blocks milestones on the plan.

**When:** at quarterly planning

**Who:** PMO lead, with the engineering managers

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Find the debt that could block a milestone.

Milestones for the next two quarters, with the services each one changes: [paste]
Debt items from the teams, with service and description: [paste]
Trends per service: duplicated code, flaky tests, overdue upgrades, change failure rate: [paste]

For each milestone list the debt items in the services it changes, and say:
- BLOCKS: the milestone can't ship until it's fixed, with the reason quoted;
- SLOWS: it adds risk or rework;
- UNRELATED.

Then list services where two or more trends got worse for two quarters.

Rules:
- If the description doesn't say why it would block, write ASK THE TEAM.
- Don't size the work.
```

### Checklist

- [ ] Engineering managers agreed on the debt measures
- [ ] Reserve set per team from its own trend
- [ ] Items that block a milestone are on the program plan with owner and date
- [ ] Reserve wasn't spent on features last quarter
- [ ] Reserve raised or lowered this quarter, with the reason written down

## Play 7.8: Build headcount and budget cases on waits and unit costs.

**When:** before every budget request

**Who:** PMO lead

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

### Prompt

```text
Play the finance partner who has to cut 10%. Question my request.

Request: [paste]
Evidence: waits, unit costs, corrections log: [paste]

Ask me eight questions, one at a time, hardest first. Wait for my answer each time.
After each answer, tell me in one sentence whether it used a number from my evidence, and what's still missing.

Include these:
- What did AI already take over, and where did those hours go?
- What happens in the first month after a cut?
- Which part would you cut yourself?

Rules:
- Stay in the role. No praise.
- At the end, list the three claims in my request with the weakest evidence.
```

### Checklist

- [ ] Each request names a wait or a unit cost, with today's value
- [ ] Three options at different levels, with what each one changes
- [ ] Hours AI took over, and where they went, stated first
- [ ] The cut you'd accept is in the document
- [ ] Figures match the scorecard finance already sees
