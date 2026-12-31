# Chapter 1: The PMO's Job Once AI Does the Tracking

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 1.1: Find where programs wait, including the waits AI adds, before you redesign the process.

**When:** each quarter, and before any process change

**Who:** TPM

**Use with:** [90-day checklist](../rollout/90-day-rollout-checklist.md)

**Skill:** [`tpm-1-1-wait-map`](../skills/tpm-1-1-wait-map/SKILL.md)

### Prompt

```text
You are helping a program manager find where programs wait.

I will paste three exports: tracker items, pull requests, and deployments. Each row has an ID and one or more dates.

Task: for each program in the tracker export, match its pull requests and deployments, and fill one row with these eight dates: request accepted, spec signed, first commit, pull request opened, first review, merge, first production deployment, available to every customer.

Rules:
- Copy dates exactly as they appear. Don't calculate the gaps between them.
- Name the source row ID beside every date.
- Where a date is missing, write NOT FOUND. Don't estimate it.
- If a pull request could belong to two programs, list it under "Unclear matches" and say why.
- Mark a change as "agent" only if the account name or commit message in the export says so. Mark every other change "unknown".

Output: one table with a row per program, then the list of unclear matches, then the list of missing dates with who is likely to know each one.

Exports:
[paste the tracker export]
[paste the pull request export]
[paste the deployment log]
```

### Checklist

- [ ] Five to ten programs picked, all shipped to customers, all crossing team lines
- [ ] Every date opened at its source for two programs picked at random
- [ ] Missing dates filled by asking the owner, never by estimate
- [ ] Waits computed with a spreadsheet formula, not by the AI session
- [ ] Evaluation runs, vendor security review, and AI compliance sign-off shown as their own steps
- [ ] No agent and human split reported unless agents had their own accounts
- [ ] The three longest waits published, with the number of programs behind them

## Play 1.2: Sort your recurring tasks into agent work and your own work.

**When:** once to start, then each quarter as tools improve

**Who:** TPM and release manager

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md)

### Prompt

```text
You are helping a [technical program manager / release manager] sort weekly tasks.

Here is everything I did last week, taken from my calendar, tickets and sent messages:
[paste the list]

For each task, answer four questions from what I wrote:
1. Are the inputs written down somewhere an agent can read?
2. Is the output format fixed?
3. Can a mistake be caught or undone before it reaches a customer?
4. Does it need judgment that no written rule covers?

Then place it:
- AGENT DOES IT: yes, yes, yes, no.
- AGENT DRAFTS, I CHECK: any of the first three is no or unclear.
- I KEEP IT: question 4 is yes.

Rules:
- If my note doesn't answer a question, write UNCLEAR and ask me one short question about it.
- Never place these under AGENT DOES IT: go or no-go, accepting a risk, agreeing a date with another team, a sign-off, a message to a customer.

Output: a table with task, the four answers, the placement, and for AGENT DRAFTS the one thing I should check first.
```

### Checklist

- [ ] The list comes from a real week, not from the job description
- [ ] Every task with a customer, a date, or a risk in it stays with a person or is checked by one
- [ ] Each task that moves has a named checker and a way to undo a mistake
- [ ] Output of tasks given fully to an agent sampled once a month
- [ ] One task moved this week, and the rest wait until that one works
- [ ] The time saved and the errors found are written down for the next review

## Play 1.3: Write a one-page charter that includes what the PMO's AI does and doesn't do.

**When:** once, then a review each quarter

**Who:** PMO lead

### Prompt

```text
You are helping a PMO lead draft a one-page charter.

Facts I will give you:
- Sponsor's goals, in their words: [paste]
- Baseline waits and defect or interface-break counts from recent programs: [paste from Plays 1.1 and 5.1]
- Requests the PMO received in the last quarter, with who asked: [paste]
- AI tools the PMO uses, and the class of data each is approved for: [paste]

Draft four sections:
1. Outcomes: three to five. For each one give the measure, today's baseline, a blank for the target, what people do, and what agents do.
2. Who we serve: who asks, what they get, the turnaround, what AI does, what a person does.
3. Decisions that stay with people.
4. Rules for our AI: which data may go into which tool, how claims cite a source, how unknowns are marked, who checks.

Rules:
- Use only the facts above. Where one is missing, write [CONFIRM: what's missing].
- Leave every target blank for me. Don't suggest numbers.
- Don't name a tool in an outcome. Outcomes describe results.
- Keep it to one page when printed.
```

### Checklist

- [ ] Each outcome has a measure, a baseline, and a target a person set
- [ ] No outcome names a tool
- [ ] Every turnaround is one the team kept in the last month
- [ ] Security has confirmed which data may go into which AI tool
- [ ] The heads of product, engineering, legal, security, and go-to-market have signed
- [ ] The next review date is in the calendar

## Play 1.4: Show what the PMO adds once AI drafts the status reports.

**When:** log corrections each week, report each quarter

**Who:** PMO lead

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

### Prompt

```text
You are helping a PMO lead write a half-page quarterly report of results.

Data:
- Correction log (claim, source that contradicted it, who caught it, date): [paste]
- Waits at the start and end of the quarter, already computed: [paste]
- Launches held or changed because of evidence: [paste]
- Other changes this quarter, such as staffing, tools, or reorganizations: [paste]

Write:
1. The waits that changed, with both numbers and the number of programs behind them.
2. The corrections: how many, in how many documents, and the two that mattered most, with what would have happened if they had gone out.
3. The decisions that changed because of evidence the PMO produced.
4. What else changed in the quarter that shares the credit.

Rules:
- Use only the numbers I pasted. Don't calculate new ones.
- Don't claim the PMO caused a change unless the data shows the action and the date.
- Include waits that grew. If the correction log is nearly empty for several weeks, say so without calling it a gain.
- No counts of meetings, reports, or documents.
```

### Checklist

- [ ] Every number traces to the correction log or the wait table
- [ ] The report names what else changed in the quarter
- [ ] The two most important corrections are described in a sentence a CFO would follow
- [ ] No activity counts
- [ ] The same measures appear in the budget request
