# Chapter 8: Ready to Build, Ready to Merge

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 8.1: Let agents start work only on items that passed the spec gate.

**When:** each time a ticket is about to go to an agent

**Who:** TPM, with the tracker's administrator

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-8-1-agent-ready-check`](../skills/tpm-8-1-agent-ready-check/SKILL.md)

### Prompt

```text
Check whether this ticket is ready for a coding agent. Judge the ticket only. Don't write code or improve the ticket.

Ticket: [paste]
Linked decision records, data contracts and interface files: [paste or list]

Answer each with YES or NO and the line that shows it:
1. Can every acceptance criterion be tested with a pass or a fail? List any that can't.
2. Is every interface the work touches linked as a file with a version?
3. Does the ticket say what the change must not touch?
4. Is there any open question, TBD, or "as appropriate"? Quote it.
5. Would two engineers build the same thing from this? If not, name the first place they'd differ.
6. Does the work need a decision that no linked record covers? Name it as a question.

Then write READY, or NOT READY with the shortest list of questions for the ticket's author.

Rules:
- Don't answer an open question yourself. Give it back.
- If a linked file wasn't pasted, write NOT CHECKED.
```

### Checklist

- [ ] Ticket passed the spec gate, with the name of the person who passed it
- [ ] Every criterion has a test that can pass or fail
- [ ] Interface files, data contracts, and decision records linked
- [ ] What the change must not touch is written down
- [ ] One ticket per agent task
- [ ] Only people can move a ticket into the agent-ready state

## Play 8.2: Agree on what "ready to merge" means for agent changes, so merged work is ready for release.

**When:** before a change merges

**Who:** release manager, with the engineering managers

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-8-2-merge-readiness-check`](../skills/tpm-8-2-merge-readiness-check/SKILL.md)

### Prompt

```text
Compare this pull request with our merge checklist. Report gaps only. Don't review the code style.

Merge checklist: [paste]
Pull request description: [paste]
Files changed and the diff: [paste]
CI results: [paste]

For each checklist item, give: item, PRESENT or MISSING, and the quote or file that shows it.
Then list:
1. statements in the description that the diff or the CI results don't support, including commands with no run on the latest commit;
2. behavior changes in the diff that no flag covers;
3. files changed that the ticket didn't mention.

Rules:
- A statement such as "all tests pass" counts only if the CI results show it.
- If you can't tell whether a change alters behavior, list it as a question for the reviewer.

Last, name the one command the reviewer should rerun, the one closest to this change's risk, and say why.
```

### Checklist

- [ ] Flag for every behavior change, tested on and off
- [ ] Release note a customer or support agent could read
- [ ] Rollback note, including what a rollback won't undo
- [ ] Contract check passed for interface changes
- [ ] Person who started the agent named as author, with a different approver
- [ ] Reviewer reran one command and compared the result

## Play 8.3: Cap open agent pull requests per reviewer, so review doesn't become the wait.

**When:** weekly, when you plan agent work for the team

**Who:** engineering manager, at the release manager's request

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

### Prompt

```text
Help me set the limit on open agent changes for one team. The numbers are exported.

Reviews completed per day for the last 20 working days: [paste]
Open changes now, with author type, age in days and size: [paste]
Longest wait we accept, in working days: [number]

Give:
1. average reviews a day, and the lowest week;
2. the open-change limit: reviews a day, from the lowest week, times the wait we accept;
3. the places people's changes usually hold, and what's left for agents;
4. agent changes to close today because they're older than [days] or conflict with the main branch;
5. the size of change, in lines, above which reviews took more than twice as long.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- If there are fewer than 10 days of data, say so and give a range.
- Don't suggest removing review.
```

### Checklist

- [ ] Limit computed from the team's own review rate
- [ ] Places reserved for people's changes
- [ ] Limit enforced where agent tasks are assigned
- [ ] Oldest agent changes reviewed first
- [ ] Stale agent changes closed, not rebased again
- [ ] Review wait and changes reopened after approval checked each week

## Play 8.4: Feed verification results into promotion, and trace AI-written tests to the criteria.

**When:** each time a build asks to move toward release

**Who:** release manager, with QA

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-8-4-test-trace`](../skills/tpm-8-4-test-trace/SKILL.md)

### Prompt

```text
Trace these tests to the acceptance criteria. Don't write new tests yet.

Acceptance criteria, numbered: [paste]
Test code: [paste]
Latest results: [paste]

For each criterion give: the tests that check it, the exact assertion, and a verdict:
- CHECKS IT: the assertion would fail if the criterion weren't met
- WEAK: the test runs the code, but a wrong answer would still pass
- NONE: no test

Then list tests that trace to no criterion, and tests that assert a value that differs from the criterion.

Rules:
- Quote the assertion. Don't judge a test from its name.
- If the code and the criterion disagree, report it. Don't assume the code is right.
```

### Checklist

- [ ] Every criterion has a test whose assertion a person read against it
- [ ] Tests that trace to nothing don't count toward verification
- [ ] Gaps listed by criterion, not by coverage percent
- [ ] Evaluation results in the same place as the test results
- [ ] Missing result treated as a failed result
- [ ] Promotion blocked by the pipeline, not by a reminder

## Play 8.5: Find agent retry loops before they burn runner time.

**When:** every week, from the CI run history

**Who:** release manager, with the platform team

**Schedule:** yes, once it has worked by hand

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-8-5-retry-loop-check`](../skills/tpm-8-5-retry-loop-check/SKILL.md)

### Prompt

```text
Find retry loops in this CI history. The counts come from the export.

Run history: change ID, author type, job, commit, result, minutes: [paste]
Our cap: [three] failures in a row on the same job

Give:
1. reruns and runner minutes per merged change, by author type;
2. changes over the cap, with the job and the number of runs;
3. jobs that both failed and passed on the same commit, as likely flaky;
4. for the three worst changes, what the agent changed between runs, if the data shows it;
5. cost of the loops at [price] per minute.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Report code fixes and repeated runs with no code change separately.
- Don't name a cause without the log line that shows it.
```

### Checklist

- [ ] Reruns and minutes split by author type
- [ ] Cap enforced for agent identities in the CI system
- [ ] Over the cap, the change waits for a named person
- [ ] Flaky tests quarantined with an owner and a fix date
- [ ] Worst three changes read each week for missing context
- [ ] Mac and GPU runner minutes shown on their own line

## Play 8.6: Set CI quotas and caching, so agent pull requests can't starve release builds.

**When:** before agents get access to the shared runners, then weekly

**Who:** platform team, at the release manager's request

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

### Prompt

```text
Propose runner classes from this queue data.

Builds for the last 10 working days: start request time, start time, minutes, class of work (release, hotfix, person, agent), runner type: [paste]
Runners we have, by type: [paste]
Longest wait we accept: release [minutes], people [minutes]

Give:
1. the busiest hour for each class of work, and the runners it needed at once;
2. reserved runners for release and hotfix, sized to that hour;
3. a split of the rest, with a cap for one agent;
4. the waits each class would have had last week under this split, for the busiest day;
5. targets built that the change didn't affect, if the data shows it.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Release and hotfix runners are never lent.
- If the data has no class of work, say what field we need to add.
```

### Checklist

- [ ] Release and hotfix builds have runners nobody else can use
- [ ] Cap per agent and per team
- [ ] Alert when a team hits its cap three days in a week
- [ ] Only affected targets built and tested
- [ ] Cache hit rate checked each month
- [ ] Release-build wait looked at daily

### Prompt: Runners and Storage

```text
Plan runner limits and retention from this data. Show the arithmetic.

Build starts per hour for four weeks, by author type and runner type: [paste]
Average minutes and storage per build: [paste]
Current autoscaling limits, retention settings and prices: [paste]
Audit retention rule for release artifacts: [paste]

Give:
1. the peak hour by day and by night, and the runners each needs;
2. autoscaling limits by time of day;
3. storage today, and under the retention you propose, in TB and money;
4. runner types that are scarce, with how much of their time agents use;
5. monthly cost before and after.

Rules:
- Never shorten retention for release artifacts or audit records.
- State the assumption behind any number that isn't in the data.
```

### Checklist: Runners and Storage

- [ ] Build starts charted by hour and by author type
- [ ] Separate limits for the day peak and the night peak
- [ ] Mac, GPU, and console runners kept for release and people first
- [ ] Short retention for builds that never merged
- [ ] Release artifacts kept as long as audit needs
- [ ] Cost per merged change compared each month

## Play 8.7: Roll out new versions of coding agents, their models, and their instruction files in stages, like any release.

**When:** each time a new agent version, model, or shared instruction file is ready

**Who:** platform lead

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

**Skill:** [`tpm-8-7-agent-version-compare`](../skills/tpm-8-7-agent-version-compare/SKILL.md)

### Prompt

```text
Compare two versions of a coding agent from a pilot. Show the counts behind each measure.

Per merged change, for each version: version, size, retries, review rounds, sent back or not, failure or rollback, cost: [paste]
Limits agreed before the pilot: [paste]

Give a table with each measure for both versions, the counts behind it, and whether it's inside the limit.
Then:
1. name the measures with too few events to compare, and how many more changes we'd need;
2. say whether the two versions worked on similar changes, by size and repository;
3. give three review comments that are new with the new version;
4. recommend widen, hold or go back, with the reason in one sentence.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Don't average over a measure that's outside its limit.
- A difference based on fewer than ten events is "too few to compare."
```

### Checklist

- [ ] Agent version and model pinned in shared configuration
- [ ] Limits written down before the pilot starts
- [ ] Pilot covers normal work for at least two weeks
- [ ] Retries, review findings, failures, and cost compared
- [ ] Previous version ready to restore
- [ ] Instruction file changes reviewed like pipeline code
