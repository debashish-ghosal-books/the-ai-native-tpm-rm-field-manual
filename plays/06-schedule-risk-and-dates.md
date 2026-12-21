# Chapter 6: Schedule, Risk, and Dates

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 6.1: Keep a critical path and a baseline that run through the waits.

**When:** at the start of a program, then every week

**Who:** TPM

**Skill:** [`tpm-6-1-schedule-gap-check`](../skills/tpm-6-1-schedule-gap-check/SKILL.md)

### Prompt

```text
Check a program schedule for gaps. Don't compute dates, float or the critical path.

Activities (ID, name, owner, duration, starts after): [paste]
Waits we measured on past programs: [paste]

List:
1. Activities with nothing before them, or nothing after them, apart from the first and last.
2. Waits from past programs that aren't here, such as security review, evaluation run, change window, app store review, vendor approval.
3. Activities whose end nobody could see. Suggest wording such as "review signed".
4. Links that look wrong, with the reason, as questions.
5. People booked on two activities that could overlap.
6. Durations shorter than the same wait took on past programs.

Rules:
- Quote IDs. Don't add activities yourself. Propose them in a separate list.
```

### Checklist

- [ ] Every wait is an activity with an owner and a measured duration
- [ ] Every activity except the first and last has a link before and after it
- [ ] Path and float computed by a scheduling tool
- [ ] No person booked twice in the same week on the critical path
- [ ] Baseline approved by the sponsor and frozen, with the date
- [ ] Actual starts and finishes entered this week
- [ ] Variance on the critical path reported in working days
- [ ] Baseline changed only through a signed change request, with the old one kept

## Play 6.2: Schedule from the narrowest step, not from the build estimate.

**When:** at planning, a look at the queue each week, and a fresh count each month

**Who:** TPM and release manager

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

**Skill:** [`tpm-6-2-narrowest-gate`](../skills/tpm-6-2-narrowest-gate/SKILL.md)

### Prompt

```text
Help me explain where work piles up. The counts are already computed.

Changes cleared per week at each step, last eight weeks: [paste]
Items waiting at each step today: [paste]
What each step does, and who does it: [paste]

Write:
1. The step with the lowest weekly count, and how much it varies from week to week.
2. The wait at each step as a formula: items waiting divided by items cleared per week. Leave the result for my spreadsheet.
3. For the narrowest step, five ways to raise its count, sorted by how soon each could take effect: checks a pipeline could do, a second trained person, grouping small changes, work that could skip it, protected hours.
4. Which step would be narrowest next if that worked.

Rules:
- Don't suggest removing a check that a law, a contract or an audit needs. List those separately.
- Don't recommend starting more work upstream.
```

### Checklist

- [ ] Weekly count known for every step from code to customer
- [ ] Program length computed from the narrowest step
- [ ] Queue limit agreed with the engineering manager
- [ ] No new agent tasks started while the queue is over its limit
- [ ] One action under way to widen the step, with an owner
- [ ] Days wanted from each shared person added up across programs, with clashes settled at steering
- [ ] Counted again this month

## Play 6.3: Rebuild forecasts when AI has made old velocity data a poor guide.

**When:** every week, before you give anyone a date

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-6-3-forecast-simulation`](../skills/tpm-6-3-forecast-simulation/SKILL.md)

### Prompt

```text
Write a script that forecasts a finish week by simulation. I will run it myself.

Inputs at the top of the file:
- items finished in each recent week, as a list;
- items remaining;
- new items per week;
- number of runs: 10,000;
- a fixed random seed, so results repeat.

Each run: pick a past week at random, subtract its count from the remaining items, add the new items for the next week, and repeat until nothing is left. Record the number of weeks.

Print: the week by which 50% and 85% of runs finished, the simple average answer for comparison, and the inputs used.

Rules:
- Plain [Python / spreadsheet formula], no outside packages, under 40 lines, with a comment on each step.
- Include one test I can check by hand: if every past week is 5 and 20 items remain with no new items, every run takes 4 weeks.
- Don't tell me what the result will be.
```

### Checklist

- [ ] At least six weeks of counts since the team's AI tools last changed, or the forecast is marked low confidence
- [ ] New items per week included
- [ ] Hand-check test passes before the real run
- [ ] Kinds of work forecast apart
- [ ] Script and inputs saved, so anyone can repeat the result
- [ ] Team confirmed the range first
- [ ] Both dates given with their odds
- [ ] Forecast logged for scoring (Play 6.9)

## Play 6.4: Watch the leading signals of a slipping milestone.

**When:** every morning, by alert

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-6-4-milestone-signals`](../skills/tpm-6-4-milestone-signals/SKILL.md)

### Prompt

```text
Draft an alert to a milestone owner. The numbers are already computed.

Milestone: [name, date, owner]
Signal that crossed its limit: [name, limit, value today, value each week for six weeks]
Items behind it: [paste]

Write at most six lines:
- the signal, the limit, and today's value;
- when it started to move;
- the three items that contribute most, with links;
- the question: expected, watching, or a risk?

Rules:
- No prediction of a slip. No cause unless an item states it.
- If the same signal fired in the last five days, say so.
```

### Checklist

- [ ] Each signal has a limit based on past milestones
- [ ] Signals computed by query, not read off a dashboard by a model
- [ ] Owner replied the same day
- [ ] Real risks moved to the log with a trigger
- [ ] Signals that fired five times with nothing behind them removed or reset

## Play 6.5: Keep one risk and issue log, with a trigger that turns each risk into an issue.

**When:** a trigger check every morning, ten minutes of review each week

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Skill:** [`tpm-6-5-risk-triggers`](../skills/tpm-6-5-risk-triggers/SKILL.md)

### Prompt

```text
Review a risk log. Today is [date].

Log (risk, chance, cost in working days, trigger, response, owner, next check): [paste]
Program plan: [paste]
Incident reports from past programs: [paste]

Report:
1. Triggers that have tripped, with the evidence.
2. Triggers no query could answer. Quote them, and ask what number, date or event would show it.
3. Rows that would be true of any program. Quote the words that make them general.
4. Risks with no response that could start tomorrow.
5. Up to three risks the log is missing. For each, quote the line in the plan or the incident report that suggests it.

Rules:
- Don't set a chance or a cost. Ask the owner.
- If you have nothing for section 5, write NONE.
```

### Checklist

- [ ] Ten open risks at most
- [ ] Each one written as cause, event, and effect
- [ ] Chance times cost computed, and rows ranked by it
- [ ] Every trigger is a number, a date, or an event a query can find
- [ ] Response agreed before the trigger trips
- [ ] Tripped risks moved to issues the same day
- [ ] Issues with no decision in five working days are on the steering asks

## Play 6.6: Run a pre-mortem on high-risk launches before the first merge.

**When:** once, before the first production change on a top-tier program

**Who:** TPM, with the release manager

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
It's three months after launch, and this launch failed. Help the team say how.

Design: [paste]
Evaluation plan: [paste]
Past incident reports: [paste]

Write 12 failure stories, two or three sentences each, in these groups: provider outage or retirement; behavior that changed after a model or prompt change; an attack through content the feature reads; cost; test cases that didn't look like real traffic; people and handover.

For each: the first sign we'd have seen, where we'd have seen it, and how many days before customers noticed.

Rules:
- Tie each story to a line in the design or an incident. Quote it.
- Nothing that could be said of any software launch.
- Don't rank them. The team does that.
```

### Checklist

- [ ] The team wrote its own list before reading the AI's
- [ ] Every story on the final list ties to something in this design
- [ ] Ranked by the team on a fixed scale
- [ ] Each one kept has a signal, a response, and an owner in the risk log
- [ ] Security threats added for any feature that reads outside content
- [ ] The design or plan changed because of at least one story

## Play 6.7: Plan reviewer time for scoring AI output as a dependency with dates.

**When:** at planning, for every AI feature with test cases

**Who:** TPM

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

### Prompt

```text
Build a scoring plan for experts who have other jobs.

Test cases to score: [number, by category]
Cases still to write: [number]
Minutes per case, from a trial of ten: [number]
Scorers, with the hours per week their managers agreed: [paste]
Date the evaluation result is needed: [date]

Write:
1. The hours formula, with the inputs filled in. Leave the result for my spreadsheet.
2. A week-by-week split across scorers, so two people score every case.
3. Which cases to score first, so a partial result is still useful.
4. A five-line request to each scorer's manager: what, how many hours, which weeks, and what slips if it doesn't happen.

Rules:
- Don't plan more than the agreed hours for anyone. If it doesn't fit, say by how much.
```

### Checklist

- [ ] Ten cases timed before the hours were estimated
- [ ] Hours agreed with each expert's manager in writing
- [ ] Scoring on the dependency table with dates
- [ ] Two people score the cases that decide the launch
- [ ] Scorers have a rubric with examples
- [ ] Progress shown in the weekly status

## Play 6.8: Plan in rolling quarters with date ranges.

**When:** each month, when you revisit the plan

**Who:** PMO lead

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

### Prompt

```text
Explain what changed between two versions of a quarterly plan.

Last month's plan with ranges: [paste]
This month's plan with ranges: [paste]
Changes approved this month: [paste]

For each item whose range moved, write one line: item, old range, new range, and the approved change or measurement that explains it.

Then list:
- items whose range moved with nothing to explain it;
- items promised to customers outside the cautious date;
- AI features with a launch date but no passed evaluation.

Rules:
- Copy dates exactly.
- "Delayed" and "accelerated" aren't reasons.
```

### Checklist

- [ ] This quarter committed with ranges, next quarter in outline
- [ ] Customers and sales hold the cautious date
- [ ] AI features show the evaluation date first, and a launch date only after they pass
- [ ] Every moved range has a reason
- [ ] Communication plan names who tells each group, and which messages AI may draft
- [ ] Plan revisited this month

## Play 6.9: Score every forecaster, human or AI, on how often the real date landed in the range.

**When:** a log entry at every forecast, a score each quarter

**Who:** PMO lead

**Skill:** [`tpm-6-9-forecast-scoring`](../skills/tpm-6-9-forecast-scoring/SKILL.md)

### Prompt

```text
Score past forecasts. The counts are already computed.

Forecast log (date made, item, low, high, stated odds, source, actual date): [paste]
Computed for each source: forecasts finished, share inside the range, average range width in days, average miss in days: [paste]

Write one short paragraph per source:
- stated odds against the share that landed inside;
- whether misses were mostly early or late;
- whether the ranges are too wide to use, quoting the width.

Then say which sources have fewer than ten finished forecasts. Those get no verdict.

Rules:
- Sources are tools, methods or roles. If a person's name appears, replace it with the role.
- Compare each source with the plain rule "as long as the last one took", using the row I included for it.
```

### Checklist

- [ ] Every date given out this quarter is in the log
- [ ] Actual dates come from the deployment log
- [ ] No verdict on fewer than ten finished forecasts
- [ ] Each source compared with the plain rule
- [ ] Ranges widened where the record says so
- [ ] People's own scores shown to them in private
