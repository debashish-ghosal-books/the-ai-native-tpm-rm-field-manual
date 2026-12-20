# Chapter 17: Executives and the First 90 Days

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 17.1: Answer "why aren't we faster?" with wait data and the AI bill.

**When:** at each executive review, and the day someone asks

**Who:** PMO lead

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md) · [90-day checklist](../rollout/90-day-rollout-checklist.md)

### Prompt

```text
Write the story for this table. The numbers are computed, so don't change them.

Days per stage, before and now, with how many projects each: [paste]
AI and build cost per delivered change: [paste]
Failure rate and recovery time, before and now, with counts: [paste]
Options to remove a wait, with cost and expected effect: [paste]

Give:
1. the answer in three sentences an executive can repeat;
2. stages that shrank, stages that grew, and the likely link between them;
3. one recommendation, with what it costs and the date we'll know if it worked;
4. the two hardest questions they'll ask, with answers from the data;
5. what the data can't show.

Rules:
- Don't claim AI caused a change the dates don't support.
- No percentages without the numbers behind them.
- Don't blame a team. Name the wait.
```

### Checklist

- [ ] Same kind of projects compared before and after
- [ ] Stage totals add up, and the count of projects is shown
- [ ] Cost and stability shown next to speed
- [ ] One wait proposed, with its cost, its effect, and a date
- [ ] Engineering leader uses the same numbers
- [ ] Numbers computed in a spreadsheet, with AI writing only the words

## Play 17.2: Get executive backing for the spec gate, the contract checks, and the agent rules.

**When:** before the first gate blocks anyone, then monthly on exceptions

**Who:** PMO lead

**Use with:** [90-day checklist](../rollout/90-day-rollout-checklist.md)

### Prompt

```text
Build the case for a policy from our own history.

Bypasses last quarter: what was skipped, who asked, what followed, days or money lost: [paste]
The three rules we want: [paste]
Exceptions we'd expect people to need: [paste]

Give:
1. one paragraph per bypass: what happened, what it cost, which rule would have caught it;
2. the total, with the sum shown;
3. the policy in under 100 words, in the sponsor's voice, for them to edit;
4. the exception path: who asks, who decides, how fast, when it ends;
5. the two objections most likely to come, with a fair answer.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Leave out names of people. Name the gap.
- If a cost is a guess, label it.
- Include any bypass that did no harm. Leaving it out will be noticed.
```

### Checklist

- [ ] Policy fits on half a page and names the three rules
- [ ] Costs come from real bypasses, with the harmless ones included
- [ ] Exception path has one decider, a time to answer, and an end date
- [ ] Gate's own turnaround published
- [ ] Sponsor's requests go through intake
- [ ] Exceptions and their outcome reported monthly

## Play 17.3: Ask executives for a written AI risk appetite.

**When:** once a year, and after any serious AI incident

**Who:** PMO lead

**Use with:** [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md)

### Prompt

```text
Draft a one-page AI risk table for our executives to edit.

Our AI features, live and planned, with what each does: [paste]
Decisions made about them in the last year, and the arguments: [paste]
Incidents and complaints that involved AI: [paste]
Limits set by law or contract, as legal wrote them: [paste]

Give a table: type of use, suggested position (allowed, with review, no), error we'd accept, worst harm we'd accept, and the real example that shows why.
Then list:
1. rows where last year's decisions disagree with each other;
2. rows only the executives can settle, as a question with two options;
3. features we run today that the draft would not allow.

Rules:
- Group by what the AI does to a person. Don't group by technology.
- Don't soften item 3.
```

### Checklist

- [ ] Grouped by use, on one page
- [ ] Accepted error and worst harm stated for each row
- [ ] Real decisions used as examples
- [ ] Features already live checked against it
- [ ] Approved and published by the sponsor, with a date
- [ ] Every launch threshold points to a row

## Play 17.4: Line up goals across product, engineering, QA, and release, so AI speed isn't measured alone.

**When:** at goal setting, then each quarter

**Who:** PMO lead

### Prompt

```text
Check our goals for conflicts between groups.

Goals for product, engineering, QA and release, with how each is measured: [paste]
Last quarter's results: [paste]

Give:
1. pairs of goals where one group can win by making another lose, with how;
2. goals that count AI use or volume, with what they'd reward if taken literally;
3. two or three shared measures that would replace them, each with today's value and its source;
4. for each group, the part of the shared measure it controls;
5. goals worth keeping as they are.

Rules:
- A shared goal needs a number we already collect.
- Say what could be gamed in your own proposal.
```

### Checklist

- [ ] No goal counts AI use or output volume alone
- [ ] Two or three measures shared by all the groups
- [ ] Speed and stability always reported together
- [ ] Today's value known for each
- [ ] Each group knows which part it controls
- [ ] Reviewed together each quarter, from one set of numbers

## Play 17.5: Run the people side of the change, starting with who loses something.

**When:** before the rollout starts, then weekly until day 90

**Who:** PMO lead

**Use with:** [90-day checklist](../rollout/90-day-rollout-checklist.md)

### Prompt

```text
Help me plan the people side of a change in how we work. I'll check it with HR.

What's changing, per group: [paste]
What has been decided about jobs, and what hasn't: [paste]
What I've heard people say, without names: [paste]

Give a table: group, what they lose, what they gain, worry they'll say, worry they may not say, what we need them to do differently in week one, who they listen to.
Then give:
1. the group most likely to agree and not do it, and the sign we'd see;
2. a part in the design to offer the group that loses most;
3. a plan of conversations: who, from whom, when, and the one thing to say;
4. an hour of practice per group, using their own work;
5. questions I can't answer yet and must say so.

Rules:
- Label guesses about worries as guesses. I'll ask.
- Never write a promise about jobs.
- If staff representatives may need to be consulted, put it first.
```

### Checklist

- [ ] Losses written down for every group, and checked with someone from it
- [ ] HR and legal consulted before the first announcement
- [ ] Question about jobs answered first, including what isn't decided
- [ ] Group that loses most has a real part in the design
- [ ] Practice on real work, within the week it's needed
- [ ] Old way has a switch-off date
- [ ] Use measured weekly, and the lowest team visited

## Play 17.6: Roll the change out over 90 days, one program at a time.

**When:** once per company, then once per program

**Who:** PMO lead

**Use with:** [90-day checklist](../rollout/90-day-rollout-checklist.md)

### Prompt

```text
Build a 90-day plan for one program from our real calendar.

Program, launch date, teams, and active releases: [paste]
Holidays, freezes and busy periods: [paste]
What we can measure today, and where each number comes from: [paste]
People available, with days per week: [paste]

Give:
1. a plan of at most 15 rows: days, what, owner, done when;
2. the five baselines, with the query or source for each, all before day 30;
3. two weeks of warnings for each gate before it blocks;
4. rows that clash with a release or a freeze, moved;
5. what we're leaving out of these 90 days, as a list;
6. the numbers to compare on day 90, and which are too small to prove anything.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Add up the days of work per person. If it's over what's available, cut rows.
- No gate turns on before its baseline exists.
```

### Checklist

- [ ] One program, with a sponsor who wants it
- [ ] Agents on their own identities before anything is split by author type
- [ ] Five baselines taken before any gate
- [ ] Each gate warns for two weeks before it blocks
- [ ] Plan fits the people available
- [ ] Same measures retaken at day 90
- [ ] Readout includes what didn't improve

## Play 17.7: Move from the rollout to a regular operating rhythm, up to the board report.

**When:** on day 90, then on its own calendar

**Who:** PMO lead

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

### Prompt

```text
Draft the board's quarterly page from these numbers. One page, no attachments.

Measures this quarter and last, with the cause we've confirmed for each change: [paste]
Launches that matter to the board, with dates as ranges: [paste]
AI risks: providers per feature, retirement dates, incidents that reached customers, open legal questions, each with an owner: [paste]
Last quarter's page and what we promised: [paste]

Give:
1. what we promised last time and what happened, first;
2. three measures, each with one sentence on the cause;
3. launches, only those with a decision or a risk;
4. at most four AI risks, each with what we're doing, by when, and who;
5. what we need from the board, or "nothing this quarter."

Rules:
- No list of AI tools or adoption numbers.
- If a cause isn't confirmed, write "cause not known yet."
- Plain words. A board member may not know any of our terms.
```

### Checklist

- [ ] Every weekly, monthly, and quarterly item has an owner and a date
- [ ] Rollout meetings closed, so the rhythm replaces them
- [ ] Board sees the same numbers as the executives
- [ ] Last quarter's promises answered first
- [ ] AI risks have an owner and a date each
- [ ] Items nobody used dropped once a year
