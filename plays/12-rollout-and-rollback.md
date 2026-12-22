# Chapter 12: Rollout and Rollback

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 12.1: Roll out in stages, and watch AI output quality at every stage.

**When:** at every release to customers

**Who:** release manager

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-12-1-stage-check`](../skills/tpm-12-1-stage-check/SKILL.md)

### Prompt

```text
Compare this rollout stage with the live version and say whether it may move on. A person decides.

Stage rules and limits: [paste]
Measures for the new and the live version, same hours, with counts: errors, speed, bad ratings, refusals, guardrail triggers, answer length, cost, sampled evaluation score: [paste]
Reports from staff: [paste]

Give:
1. a table: measure, live, new, limit, inside or outside;
2. whether the stage has run long enough and has enough conversations;
3. measures that moved a lot and are still inside the limit;
4. reports with the same theme, with counts;
5. MOVE ON, STAY or STOP, with the deciding measure.

Rules:
- One measure outside its limit means STOP, even if the rest improved.
- Too few conversations means STAY.
```

### Checklist

- [ ] Stages, minimum time, and minimum count set per tier before the rollout
- [ ] Same hours compared for both versions
- [ ] Bad ratings, refusals, length, and cost watched with errors and speed
- [ ] Staff can report a bad answer in one step
- [ ] A limit crossed stops the rollout without a meeting
- [ ] Watch continues for a week at full rollout

## Play 12.2: Run design-partner betas for AI features, and turn the partners' feedback into evaluation cases.

**When:** four to eight weeks before general release of a new AI feature

**Who:** TPM, with product

**Use with:** [AI release checklist](../release/ai-release-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Turn these beta reports into themes and evaluation cases.

Reports with ID, partner, question, answer and comment, personal data removed: [paste]
Our current evaluation cases, by category: [paste]

Give:
1. themes with a count, the partners affected, and two quotes each;
2. for each theme: wrong answer, right but not useful, refused, too slow, or request for a new feature;
3. new evaluation cases: input, what a right answer must contain, what it must not;
4. themes our set already covers, where the score says we should have passed;
5. reports you couldn't place, by ID.

Rules:
- The counts must add up to the number of reports.
- One loud partner isn't a theme. Show how many partners reported it.
- Don't write the right answer when you aren't sure. Write ASK THE PARTNER.
```

### Checklist

- [ ] Partners chosen to match the customers you'll launch to, including the hard ones
- [ ] Data use, length, and reporting agreed in writing
- [ ] One-step report that attaches the question and the answer
- [ ] Groups checked against the raw reports
- [ ] Confirmed failures added to the evaluation set
- [ ] Results reported against the launch thresholds
- [ ] Partners told what changed because of them

## Play 12.3: Trigger rollback from AI signals as well as errors, and roll back whichever part changed, the code or the AI configuration.

**When:** once to set up, tested at each top-tier release

**Who:** release manager, with the platform team

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Help me decide what to roll back. Customers are affected now, so be short.

Release record with times, code versions and AI configuration versions: [paste]
When the problem started, and the signal: [paste]
Version rules between code and configuration: [paste]

Give, in this order:
1. what changed in the hours before it started;
2. roll back CONFIGURATION, CODE or BOTH, and the version or pair to return to;
3. whether that pair has run together before, with dates;
4. anything the rollback won't undo, such as a data change or a sent message;
5. how we'll know within 10 minutes that it worked.

Rules:
- If the cause isn't clear, choose the last pair that ran within its limits.
- Don't suggest a new fix.
```

### Checklist

- [ ] Bad ratings, refusals, guardrail triggers, and cost can each trigger a rollback
- [ ] Triggers run automatically, with a second failed check before they act
- [ ] Release record names the live pair of code and configuration
- [ ] Configuration can go back without a code release
- [ ] Pair that can't work together is refused by the pipeline
- [ ] Rollback tested in staging for this release, with the time it took

## Play 12.4: Give every flag an owner and an end date, and let agents remove the dead ones.

**When:** weekly report, with a build check at all times

**Who:** release manager, with the engineering teams

**Schedule:** yes, once it has worked by hand

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

**Skill:** [`tpm-12-4-flag-cleanup`](../skills/tpm-12-4-flag-cleanup/SKILL.md)

### Prompt

```text
Find flags that are ready to remove, and prepare the first removal.

Flag list: name, owner, purpose, state, last changed, removal date: [paste]
Places each flag is used in the code: [paste]

Give:
1. flags at one state for over 30 days and past their date, oldest first;
2. flags with no owner or no date, with the last person who changed them;
3. flags that must stay, such as off switches for AI features, and why;
4. for the first flag: which side of each branch stays, files to change, tests to delete, and settings to remove afterward;
5. flags that depend on each other, so the order matters.

Rules:
- Never remove a flag marked permanent.
- Keep the behavior customers have today. If you can't tell which side is live, stop.
```

### Checklist

- [ ] Build fails for a flag with no owner or removal date
- [ ] Off switches for AI features marked permanent and tested yearly
- [ ] Flags past their date reported by owner each week
- [ ] Agent opens the removal, and the owner reviews it
- [ ] Setting removed from the flag system after the code ships
- [ ] Total count watched month to month

## Play 12.5: Test AI-rewritten services on shadow traffic before switching.

**When:** before live traffic moves to a service an agent rewrote

**Who:** engineering team, at the release manager's request

**Skill:** [`tpm-12-5-shadow-diff`](../skills/tpm-12-5-shadow-diff/SKILL.md)

### Prompt

```text
Group the differences between an old service and its rewrite.

Differing pairs: request, old response, new response, with personal data removed: [paste]
Total requests compared: [number]
What the rewrite was supposed to change on purpose: [paste]

Give:
1. groups by cause, with the count, share of all requests, and three examples each;
2. for each: INTENDED, HARMLESS FORMAT CHANGE, BREAKS A CONSUMER or WRONG RESULT;
3. what in the old code explains it, if I pasted the code;
4. pairs you couldn't explain, by ID;
5. test cases to add, one per group.

Rules:
- The counts must add up to the number of differing pairs.
- Put any wrong result first, however rare.
- A person decides what's a fix. Don't write "safe to switch."
```

### Checklist

- [ ] Writes, payments, emails, and calls to others switched off in the copy
- [ ] Enough traffic to include month-end or other unusual cases
- [ ] Every group of differences has a person's decision
- [ ] Nothing left unexplained
- [ ] Each group added as a test
- [ ] Old version kept running, ready to switch back
- [ ] Switched over in stages

## Play 12.6: Run synthetic user journeys after every rollout step, including AI journeys.

**When:** after every rollout step

**Who:** platform team, at the release manager's request

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

### Prompt

```text
Draft synthetic journeys from these acceptance criteria.

Acceptance criteria: [paste]
Screens and steps of the core flows: [paste]
Test accounts available: [paste]

For each core flow give: the steps, the checks after each step, the time limit, and the test data.
For flows with an AI answer, replace exact text with checks that hold every time: facts it must contain, sources it must link, things it must never say, length, time and cost.

Then list criteria no journey covers.

Rules:
- Never check for an exact AI sentence.
- Facts must be compared with the live source, not with a value typed into the script.
- Use only the test accounts listed.
```

### Checklist

- [ ] One journey per core flow, reviewed against its criteria
- [ ] AI journeys check facts, sources, refusals, time, and cost
- [ ] Facts compared with the live source
- [ ] One retry rule, so a single odd answer doesn't stop a release
- [ ] Failure stops the rollout automatically
- [ ] Journeys run from outside, the way a customer connects

## Play 12.7: Block migrations that can't be reversed, especially ones agents write.

**When:** at every database change

**Who:** platform team, at the release manager's request

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-12-7-migration-rollback-check`](../skills/tpm-12-7-migration-rollback-check/SKILL.md)

### Prompt

```text
Review this database change for whether we can roll back after it runs.

Migration files: [paste]
Code that reads or writes these tables, in every service: [paste]
Table sizes and busiest hours: [paste]
Database and version: [paste]

Give:
1. each statement that drops, renames, changes a type or adds a rule old data may break;
2. whether the previous version of the code still works after it runs, yes or no, with the line that breaks;
3. the same change split into add, copy and remove, across releases;
4. statements that could lock a large table, with the safer form for this database;
5. what can't be undone, and how long a restore would take to test.

Rules:
- "The tests pass" doesn't show a rollback works.
- If I didn't paste a service that uses the table, name it as a risk.
```

### Checklist

- [ ] Check in the build blocks drops, renames, and type changes in one step
- [ ] Previous version of the code tested against the new database
- [ ] Code stops using the old column in one release, and the column is dropped in a later one
- [ ] Locks checked against table size and busy hours
- [ ] Pull request says what a rollback won't undo
- [ ] Rule written in the agent instruction file

## Play 12.8: Track change failure rate and recovery time by kind of change as release volume rises.

**When:** monthly, over the last 13 weeks

**Who:** release manager

**Schedule:** yes, once it has worked by hand

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

**Skill:** [`tpm-12-8-failure-rate-by-kind`](../skills/tpm-12-8-failure-rate-by-kind/SKILL.md)

### Prompt

```text
Explain our change failure rates by group. Show the counts.

Changes in the last 13 weeks: ID, date, author type, kind: [paste]
Incidents and rollbacks, with the change that caused each: [paste]
The 13 weeks before that, same fields: [paste]

Give:
1. per group: changes, failures, rate, median recovery time, and the same for the earlier period;
2. which differences the counts can support, using at least 100 changes and 10 failures per group;
3. for groups under that, a list of each failure with its cause;
4. release volume next to the number of incidents, for both periods;
5. incidents with no change linked, as a share of the total.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Don't call a rate better or worse when the counts are too small. Say so.
- Don't explain a rise with a cause that isn't in the data.
```

### Checklist

- [ ] Every incident linked to the change that caused it
- [ ] Author type taken from identities, not from a guess
- [ ] Counts shown next to every rate
- [ ] Groups with too few failures read one by one
- [ ] Gates changed only where the counts support it
- [ ] Failure rate reported next to release volume

## Play 12.9: Define incident severity for harmful or wrong AI output, not only for outages.

**When:** once to set up, then at every report of a harmful answer

**Who:** release manager

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Help me place this report on our severity table. A person sets the level.

Severity table for AI output: [paste]
Report: what the customer asked, what the AI answered, when: [paste]
Other reports that look alike in the last 7 days: [paste]

Give:
1. the level the table supports, and the line that decides it;
2. the harm if the answer is believed and acted on;
3. how many others may have had the same answer, and how to count them in the logs;
4. the first action and who may take it, from the table;
5. what to save now, before it's deleted: conversation, versions, documents it read.

Rules:
- If it could fit two levels, choose the more serious one and say why.
- Don't look for the cause yet.
```

### Checklist

- [ ] Levels cover wrong, harmful, and leaked output, and actions an agent took
- [ ] A data leak also goes to the privacy lead the same day
- [ ] Support can read the table and set a level without engineering
- [ ] Person on call may switch an AI feature off without a meeting
- [ ] Conversation, versions, and documents saved within the hour
- [ ] Affected customers counted from the logs and told
- [ ] AI incidents counted in the failure rates (Play 12.8)
