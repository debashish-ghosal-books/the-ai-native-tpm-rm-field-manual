# Chapter 16: Roles, Hiring, and Coaching

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 16.1: Turn your launch and release know-how into checklists and agent instructions.

**When:** before someone leaves or changes role, and after every incident

**Who:** TPM or release manager

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-16-1-know-how-interview`](../skills/tpm-16-1-know-how-interview/SKILL.md)

### Prompt

```text
Interview me about how I check a release before it ships. I've done this for years and I skip over things that feel obvious.

My role and the systems I release: [paste]
Our current checklist: [paste]

Ask one question at a time. Cover: what I look at first, what makes me wait, what I'd never let ship, the worst release I remember, what a new person gets wrong, and who I call.
When I say "it depends" or "you just know," ask what I was looking at the last time it happened.

After 12 questions, give a table: what I said, quoted; then CHECK A MACHINE CAN RUN, RULE FOR AN AGENT, or STEP FOR A PERSON; then the wording.

Rules:
- Use my words. Don't add good practice I didn't mention.
- Mark anything the current checklist already has.
```

### Checklist

- [ ] Interview done with the person who knows, and corrected by them
- [ ] Each habit turned into a pipeline check, an agent rule, or a checklist line
- [ ] Machine checks built, with an owner and a date
- [ ] Agent rules stored in the repository they apply to
- [ ] Someone else ran a release from the checklist alone
- [ ] Reviewed after every incident

### Prompt: Release Steps as Code

```text
Draft a runbook entry and pipeline step for each manual release step in this material. Secrets and internal hostnames have been redacted.

Scripts, shell history and notes: [paste]
Pipeline we use, with one existing step as the pattern: [paste]

For each step, in order, give:
1. what it does, in one line;
2. the exact command, copied from the input;
3. what the engineer checks before moving on;
4. the sign of failure;
5. how to undo it;
6. the pipeline step, in the same pattern.

Rules:
- Never write a command, option, path or host that isn't in the input. Write UNKNOWN and the question to ask.
- If two notes disagree, show both and don't choose.
- Mark any step that needs a person's judgment, and don't automate it.
```

### Checklist: Release Steps as Code

- [ ] Secrets and hostnames redacted before anything was pasted
- [ ] Every command found in the source material
- [ ] Every UNKNOWN answered by the engineer
- [ ] Draft followed line by line during one real release
- [ ] Undo tested, not only written
- [ ] Merged through normal review, under an identity limited to that step

## Play 16.2: Build the technical depth the role now needs, starting with a real audit.

**When:** one artifact a month, and in a new hire's first four weeks

**Who:** TPM or release manager

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md)

### Prompt

```text
Help me read this technical file. I run programs and don't write code for a living.

File or report: [paste]
Why I'm reading it: [for example, to decide whether a date is safe]

Give:
1. what this is and who writes it, in two sentences;
2. the five lines that matter for my question, quoted, each explained in plain words;
3. what would look different if there were a problem;
4. three questions to ask the engineer, with what a good and a worrying answer sound like;
5. words I should learn from it, one line each.

Rules:
- If the file doesn't answer my question, say so first.
- Mark anything you're inferring. I'll check your explanation with an engineer.
```

### Checklist

- [ ] One artifact a month chosen from a live program
- [ ] Read with an engineer, after trying it alone
- [ ] One number in your own report checked with a query you wrote
- [ ] New hire's audit has a scope, a checklist, and an owner to ask
- [ ] Findings presented in week four, with fixes and names
- [ ] Fixes tracked until closed

## Play 16.3: Publish one ladder for program and release roles, built around the work AI doesn't do, and reward by it.

**When:** once to publish, then at every review cycle

**Who:** PMO lead, with HR

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md)

### Prompt

```text
Find what our ladder rewards that agents now do.

Ladder for program, project and release roles: [paste]
Task sort showing what moved to agents: [paste]
Five recent promotion write-ups, with names removed: [paste]

Give:
1. ladder lines that reward volume, such as meetings, reports or hours, quoted;
2. lines about tasks the sort gave to agents;
3. what the promotion write-ups actually praised, with counts: decisions, checks, coordination, rescues;
4. a replacement for each line in 1 and 2, written as something the person decides or checks, with the evidence to bring;
5. levels where two neighbors now read the same.

Rules:
- Every replacement must be something a manager could see proof of.
- Don't reward using AI. Reward what came of it.
```

### Checklist

- [ ] Levels described by what the person decides and checks
- [ ] Technical depth stated at each level
- [ ] Lines that reward volume removed
- [ ] Draft tested on current staff before publishing
- [ ] Self-reviews ask for one check added or step automated, with proof
- [ ] Late-night rescues logged as gaps, with the fix credited
- [ ] HR agreed the change and its timing

## Play 16.4: Interview with AI allowed, on work that has planted problems.

**When:** for every open program or release role

**Who:** PMO lead

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md)

### Prompt

```text
Help me build an interview exercise with planted problems. Interviewers will check it before use.

Role, level and what the person will decide in the job: [paste]
A real PRD or release record from us, with names and numbers changed: [paste]

Give:
1. a version of about one page that reads naturally;
2. four planted problems: one claim with no source, one missing failure case, one thing that can't be tested, one date that conflicts;
3. a half-page AI-written summary of the document with one wrong date planted in it, and where that date sits;
4. where each planted problem is, and why someone might miss it;
5. a score sheet: what a full, half and zero answer look like;
6. two follow-up questions per problem that don't give it away.

Then solve the exercise yourself as a candidate's assistant would, and list which problems you'd miss.

Rules:
- Nothing that depends on knowing our company or one country's customs.
- The exercise must fit in 45 minutes.
```

### Checklist

- [ ] Same exercise, time, and score sheet for every candidate
- [ ] Candidates told in advance that AI is allowed
- [ ] Exercise run through an assistant first, so you know what it misses
- [ ] Scored on what was found, checked, and decided
- [ ] Each interviewer scored before the discussion
- [ ] Names and company data changed in the material
- [ ] HR reviewed the exercise and the sheet

## Play 16.5: Coach people toward the judgment work, whether AI took their tasks, they trust it too much, or they won't use it.

**When:** within two weeks of a task moving to an agent, then every two weeks for three months

**Who:** PMO lead

### Prompt

```text
Help me prepare a coaching conversation. Don't write a script for me to read out.

What changed in this person's work: [paste]
What I've seen, as facts with dates: [paste]
Work we need done that fits their experience: [paste]

Give:
1. what they may feel they've lost, in one or two sentences;
2. the plain statement of what moved and what's theirs now;
3. two possible first assignments, each with an outcome and a date, and what it would show;
4. three open questions to ask before I propose anything;
5. what I should avoid saying, with the reason;
6. what I'd need to be honest about if the role is getting smaller.

Rules:
- Use only the facts I gave. Don't guess at motives.
- No personal details should be pasted here. If you see any, tell me to remove them.
```

### Checklist

- [ ] Person heard what moved, and why, from their own manager
- [ ] First assignment has an outcome and a date
- [ ] Checking practiced together on real drafts
- [ ] Skeptics given review work, not a training course
- [ ] Flags from junior staff thanked in the meeting, right or wrong
- [ ] Meetings every two weeks, for three months
- [ ] Honest answer given about the future of the role

## Play 16.6: Protect release on-call as agent changes increase deployments.

**When:** monthly, as releases grow

**Who:** PMO lead, with the release manager

**Schedule:** yes, once it has worked by hand

**Use with:** [Ladder and interview exercises](../people/ladder-competency-matrix-and-interview-exercises.md)

**Skill:** [`tpm-16-6-on-call-load`](../skills/tpm-16-6-on-call-load/SKILL.md)

### Prompt

```text
Review our on-call load.

Pages for the last three months: time, service, alert, action taken, change that caused it, author type: [paste]
Rotation and working hours: [paste]

Give:
1. pages per shift, and how many outside working hours, by month;
2. alerts that led to no action, by name and count;
3. pages tied to agent changes, and the hour those changes deployed;
4. groups of alerts that always arrive within five minutes of each other, comparing the times themselves and not rounded ones;
5. the three changes that would remove the most night pages, with how many each would have removed;
6. shifts with more than [number] night pages, without naming people.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Group pages by the date a shift starts, with the time of day removed.
- Use only the log. Don't estimate.
- Deleting an alert needs the service owner's yes. Say who to ask.
```

### Checklist

- [ ] Pages per shift and at night tracked monthly
- [ ] Share from agent changes known
- [ ] Agent changes to top-tier services held outside working hours
- [ ] Alerts with no action fixed or deleted
- [ ] Agent summaries confirmed by the person on call before anyone acts
- [ ] Time off after a bad night is normal, and used
- [ ] Load shown to leaders next to release volume
