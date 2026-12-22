# Chapter 2: Status You Can Trust

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 2.1: Have an AI session rate status from tracker exports, with evidence for every rating.

**When:** every week, on report day

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-2-1-status-from-export`](../skills/tpm-2-1-status-from-export/SKILL.md)

### Prompt

```text
You are rating program status from a tracker export. Today is [date].

Definitions:
- GREEN: on track against the baseline date and free of open risks.
- YELLOW: a named risk, an open mitigation, and a named mitigation owner.
- RED: a missed milestone, no credible path to the date, or a risk with no open mitigation or no mitigation owner.
- UNCONFIRMED: the item is on the list of failed tracker checks I paste below.

Rules:
- Give every milestone, epic, dependency and open risk in the export its own row. Don't group or skip any.
- For every rating, cite the ticket, pull request or pipeline run ID and its date. Use only evidence dated before [date].
- If you find no evidence, write [CONFIRM: what evidence is missing] in place of a rating.
- Copy dates from the export. Don't calculate or predict any.
- Don't use the words minor, slight, broadly, or on track. Give the number of days or items.
- Rate the program no greener than its worst item on the critical path.

Output:
1. Table: ID, item, owner, baseline date, current date, rating, evidence, what changed since last week.
2. Asks: decisions needed, who decides, needed by, cost of not deciding.
3. Questions for owners, one line each.

Export: [paste]
Items that failed the tracker checks: [paste]
Last week's report: [paste]
```

### Checklist

- [ ] Tracker checks run first (Play 2.3), and the failed items pasted in
- [ ] Dates held outside the tracker added by hand, with who gave them and when
- [ ] Every rating has an ID and a date beside it
- [ ] No row says CONFIRM without a question sent to its owner
- [ ] The program rating matches the worst critical-path item

## Play 2.2: Check the AI-drafted status report against the source before it goes out, starting with what it left out.

**When:** every week, before anyone else sees the report

**Who:** TPM

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-2-2-status-check`](../skills/tpm-2-2-status-check/SKILL.md)

### Prompt

```text
Compare two lists. Report differences only.

List A is the export. List B is the drafted report.

1. List every ID in A that isn't in B.
2. List every ID in B that isn't in A.
3. For IDs in both, list every difference in owner, state, baseline date or current date. Show A's value and B's value side by side.
4. Quote every sentence in B that describes size or severity without a number, such as minor, slight, mostly, or on track.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Don't judge which list is right. Don't rewrite the report.
- Count the rows in A and in B by type, and show both counts.
- If nothing differs in a section, write NONE.

List A: [paste the export]
List B: [paste the draft]
```

### Checklist

First pass, what's missing:

- [ ] Row counts match the export for milestones, epics, dependencies, and risks
- [ ] Every missing ID looked up and added or explained
- [ ] Ten oldest blockers at the top, with ages taken from the board

Second pass, what's wrong:

- [ ] Source opened for every red and yellow item
- [ ] Source opened for every item on the critical path
- [ ] Source opened for five green items picked at random
- [ ] Words that hide a number replaced with the number
- [ ] Each claimed change found in last week's report
- [ ] Every correction logged with claim, source, and reviewer

## Play 2.3: Test whether the tracker is true before you build reports on it.

**When:** every week, before anyone drafts the report

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Skill:** [`tpm-2-3-tracker-truth-check`](../skills/tpm-2-3-tracker-truth-check/SKILL.md)

### Prompt

```text
You are checking whether a tracker matches the work. Today is [date].

I will paste a tracker export and a list of pull requests merged or open.

Flag an item under each check it fails:
1. STATE: in progress but all its pull requests have merged, or done with a pull request still open.
2. DATE: due within 30 days, and the last date confirmation is more than 14 days old or missing.
3. SILENCE: in progress with no commit, comment or state change for seven working days.
4. UNTRACKED: a merged pull request that names no tracker ID.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Show the two facts that conflict, each with its ID and date.
- Don't fix anything, and don't guess which side is right.
- If the export has no field for something, say so once at the top.

Then write one question per failed item, addressed to its owner, in one sentence that can be answered with yes, no, or a date.

Tracker export: [paste]
Pull requests: [paste]
```

### Checklist

- [ ] All four checks run on the same day each week
- [ ] Each failing item counted once in the match rate
- [ ] Match rate computed in a spreadsheet: items that pass, divided by items in scope
- [ ] Match rate and unconfirmed critical-path items printed on the report's first line
- [ ] Failed items rated unconfirmed, never green
- [ ] Owners' replies recorded on the ticket with the date
- [ ] Work with no pull requests checked by date only

## Play 2.4: Stop AI meeting notes from creating commitments nobody made.

**When:** after every meeting an AI assistant records

**Who:** TPM

**Skill:** [`tpm-2-4-meeting-commitments`](../skills/tpm-2-4-meeting-commitments/SKILL.md)

### Prompt

```text
Sort this meeting transcript. Don't summarize it.

Make four lists:
1. DECISIONS: something was settled, and you can quote the words that settled it.
2. COMMITMENTS: a person said they will do their own work by a stated time.
3. SUGGESTIONS: an idea, or work proposed for someone else, or work with no date.
4. OPEN QUESTIONS.

Rules:
- For every line, quote the exact words, with the speaker and the time in the recording.
- If one person says another person will do something, it's a SUGGESTION.
- "Could", "should", "probably", "let's try" and "I think" never make a commitment.
- If the speaker isn't clear, write SPEAKER UNKNOWN.
- Don't add an owner or a date that nobody said.

Then write one short message per person, listing only the lines that name them, and ask them to reply confirm, correct, or reject to each.

Transcript: [paste]
People in the meeting: [paste]
```

### Checklist

- [ ] Automatic ticket creation from meeting notes is off, or goes to a "proposed" state
- [ ] Reports and forecasts ignore the "proposed" state
- [ ] Decisions read aloud before the meeting ended
- [ ] Each person was sent only their own lines, the same day
- [ ] Only confirmed lines are in the tracker, with the reply linked
- [ ] Lines nobody confirmed in two working days are on the next agenda
- [ ] Legal has said which meetings may be recorded and how long transcripts are kept

## Play 2.5: Decide which agent may write which tracker field.

**When:** once per tracker, then a daily query and a review each quarter

**Who:** TPM, with the tracker's administrator

**Schedule:** yes, once it has worked by hand

**Skill:** [`tpm-2-5-agent-field-audit`](../skills/tpm-2-5-agent-field-audit/SKILL.md)

### Prompt

```text
You are auditing tracker changes made by agents in the last 24 hours.

Protected fields, which no agent may change: owner, due date, baseline date, risk acceptance, sign-off, "won't do".
Propose-only fields, which an agent may suggest in a comment: description, acceptance criteria, estimate, priority.
Agent accounts: [paste the list]

From the change history below, list:
1. Every change to a protected field by an agent account: ID, field, old value, new value, time, account.
2. Every direct change to a propose-only field by an agent account.
3. Every item where two accounts changed the same field more than once.
4. Open tickets filed by each agent, with a count. Mark any agent over [10].

Rules:
- Copy values exactly. Don't revert or edit anything.
- If a change was made by a person's account, leave it out unless it appears in list 3.

Change history: [paste]
```

### Checklist

- [ ] Every agent that can write to the tracker is on the list, including built-in ones
- [ ] Each agent has its own account, and a test change shows that account in the history
- [ ] The field table is agreed with the team leads and published
- [ ] Protected fields are locked by permission, or watched by a daily query
- [ ] Agent-filed tickets land in triage and stay out of forecasts
- [ ] Each agent's open tickets are capped
- [ ] A change to a protected field goes back to its old value the same day, and the agent's owner is told

## Play 2.6: Bind every AI-drafted program artifact to one shared schema with stable IDs.

**When:** once per artifact type, then at every schema change

**Who:** TPM

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Check this artifact against its schema. Report problems only.

Schema: [paste the column names, allowed values, ID format and date format]
IDs already in use, from the roadmap: [paste]

List:
1. Columns missing, added or renamed.
2. Values outside the allowed list.
3. IDs in the wrong format, duplicated, or not on the list of IDs in use.
4. Dates in the wrong format.
5. Blank cells that aren't marked UNKNOWN.

Rules:
- Don't fill a blank, invent an ID, or correct a date.
- Give the row and column for every problem.
- If the artifact passes, write PASS and the number of rows checked.

Artifact: [paste]
```

### Checklist

- [ ] One schema each for roadmap, dependency table, risk log, status report, and readiness checklist
- [ ] One artifact creates each kind of ID, and every other artifact quotes it unchanged
- [ ] Unknown facts marked UNKNOWN, not left blank
- [ ] The format check runs before a person reads the draft
- [ ] Prompts that use a schema are updated the day it changes

## Play 2.7: Run launch-blocker war rooms with an AI scribe and one named decider.

**When:** the hour a launch blocker or a cross-system outage needs more than one team

**Who:** TPM or release manager

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

**Skill:** [`tpm-2-7-war-room-scribe`](../skills/tpm-2-7-war-room-scribe/SKILL.md)

### Prompt

```text
You are the scribe for a war room. You record. You don't diagnose.

From the chat I paste, keep three things up to date:
1. TIMELINE: time, what happened, who said it, link or quote.
2. BLOCKERS: item, owner, next step, time of the next check.
3. DRAFT UPDATE: five lines for leaders. What is affected, since when, what is being done, what decision is needed, time of the next update.

Rules:
- Use only what's in the chat. If an owner or time isn't stated, write NOT STATED.
- Write a cause only if a named person confirmed it. Until then write "cause not confirmed".
- Keep guesses out of the draft update, even when someone in the chat states one.
- Mark anything that contradicts an earlier line.

Time now: [time]
Decider: [name]. Coordinator: [name].
Chat since the last update: [paste]
```

### Checklist

- [ ] Decider and coordinator named in the first message
- [ ] Update interval announced, such as every 30 minutes
- [ ] Coordinator checks each draft against the chat before sending
- [ ] No cause sent to executives until a named person confirmed it
- [ ] Every blocker has an owner and a next check time
- [ ] The timeline is saved for the retrospective

## Play 2.8: Hand programs across time zones in writing, including who owns the agents' overnight output.

**When:** at the end of every working day, at each site

**Who:** TPM or release manager

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-2-8-site-handoff`](../skills/tpm-2-8-site-handoff/SKILL.md)

### Prompt

```text
Draft an end-of-day handoff from [site] to [site]. Today is [date].

Sources: tracker changes today, open pull requests, agent tasks still running, and the program channel. I paste them below.

Write five sections, each as short rows:
1. CHANGED TODAY: item, what changed, link.
2. BLOCKED: item, what it waits for, owner.
3. DECISIONS WAITING: the question, who decides, needed by.
4. AGENTS RUNNING OVERNIGHT: task, agent, who started it, when it should finish, reviewer on the next site.
5. DON'T TOUCH: anything that must wait for its owner, and why.

Rules:
- If an agent task has no reviewer, write REVIEWER MISSING in capitals.
- Copy links and IDs exactly.
- Nothing from before today unless it's blocked.

Sources: [paste]
```

### Checklist

- [ ] The person handing off read the draft and corrected it
- [ ] Every overnight agent task has a named reviewer who is awake when it finishes
- [ ] It's clear which agent results the next site may act on
- [ ] Every decision waiting has a name and a time
- [ ] The next site replied to say they read it

## Play 2.9: Give leaders one scorecard for programs and releases.

**When:** refreshed each week, reviewed each month

**Who:** PMO lead

**Schedule:** yes, once it has worked by hand

### Prompt

```text
Write the commentary for a scorecard. The numbers are already computed, so don't change or recalculate any.

Scorecard this period and last period: [paste]
Known events this period (releases, incidents, staffing, tool or model changes): [paste]

Write at most five lines. Each line covers one measure that moved:
- the measure, both numbers, and the direction;
- the event that could explain it, if one is on my list;
- "cause not known" if none is.

Rules:
- Skip measures that moved by less than [x%].
- Don't call a change good or bad unless its target is in the scorecard.
- Don't add a measure that isn't there.
```

### Checklist

- [ ] Every number comes from a query or a spreadsheet, with its source named
- [ ] The scorecard shows outcomes (lead time, waits, change failure rate, recovery time) before activity
- [ ] The AI measures are there: share of changes opened by agents, rework on them, corrections in AI-drafted reports, evaluation pass rate, AI cost per unit
- [ ] Definitions match the engineering managers' scorecard
- [ ] Other dashboards that show the same measure are retired

## Play 2.10: Use steering meetings for decisions, and written updates for status.

**When:** a day before every steering meeting

**Who:** PMO lead, with the TPM

**Use with:** [Brief and steering templates](../program/steering-committee-and-weekly-brief-templates.md)

### Prompt

```text
Turn this checked status report into a steering agenda of at most 30 minutes.

Status report: [paste]
Asks still open from last time: [paste]

For each ask write:
- the decision as a question that can be answered yes, no, or A or B;
- who decides;
- needed by, and what slips if it isn't decided, quoting the report;
- the recommendation, if the report contains one.

Order them by how soon they're needed.

Rules:
- Leave out anything that's only information.
- If an ask has no decider or no date, list it under "Not ready" and say what's missing.
- If there are no ready asks, write: CANCEL THE MEETING.
```

### Checklist

- [ ] Report sent a full day before
- [ ] Every ask names who decides and what waiting costs
- [ ] The meeting opens with the first ask, not with status
- [ ] Each ask ends as a decision or a named next step, written down in the room
- [ ] Meeting cancelled when nothing needs deciding
