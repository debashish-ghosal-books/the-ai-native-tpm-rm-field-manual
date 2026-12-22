# Chapter 4: The Business Case, Intake, and Specs

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 4.1: Check that the data is ready before you commit to a date.

**When:** at intake, before an AI feature gets a date

**Who:** TPM, with the data's owner and privacy

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md)

**Skill:** [`tpm-4-1-data-readiness-profile`](../skills/tpm-4-1-data-readiness-profile/SKILL.md)

### Prompt

```text
Profile this data export for a feasibility check. Don't fix anything.

Feature: [one sentence on what the feature will do, and for whom]
Field list with meanings, if we have one: [paste]
Export, with real identifiers removed: [paste, or attach]

Report:
1. Rows, date range, and the share of blanks in each field.
2. Duplicates, and the rule you used to call them duplicates.
3. Impossible or suspicious values, with three examples each.
4. Fields that look like personal, payment, or health data, and why.
5. Groups of customers or cases that are missing or rare, using only fields in the export, such as language, region or product.
6. Ten questions for the data owner.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Show the count behind every percentage.
- Say what you can't tell from the export. Don't say whether the data is "good".
```

### Checklist

- [ ] Data owner, engineering lead, and privacy in the same meeting
- [ ] Owner named, and the source of each refresh known
- [ ] Permission confirmed in writing for this purpose, including testing by a vendor
- [ ] 200 real records read by a person with the owner
- [ ] Age of the data at the moment the feature reads it written down
- [ ] Languages, regions, and customer groups the data leaves out listed
- [ ] Test cases counted, with named scorers and hours on the plan
- [ ] Every no-go dated on the dependency table or cut from the launch

## Play 4.2: Hold the start of work until every acceptance criterion can run as a test.

**When:** at intake, for every spec before work starts

**Who:** TPM

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Check whether this spec can be tested. Don't improve it.

Spec and acceptance criteria: [paste]

For each criterion:
1. Write a test outline: starting state, action, result someone can observe.
2. If you can't, write CAN'T TEST and the exact word or gap that stops you.

Then list:
3. User actions with no criterion for failure, such as an empty input, a timeout, or no permission.
4. Two criteria that can't both be true, if there are any.

Rules:
- Don't invent a value to make a criterion testable. If the spec says "fast", write CAN'T TEST: no number for "fast".
- Quote the spec for every finding.
- End with two counts: criteria that can be tested, and criteria in total.
```

### Checklist

- [ ] Every criterion has a starting state, an action, and a visible result
- [ ] Every user action has at least one failure criterion
- [ ] CAN'T TEST items went back to the author, or have a written decision
- [ ] No number in the spec came from the AI check
- [ ] First-try pass rate recorded: criteria that passed, over criteria in total

## Play 4.3: Review AI-written PRDs for invented constraints, uncounted themes, and missing edge cases.

**When:** before any AI-drafted PRD goes to review

**Who:** TPM

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-4-3-prd-source-check`](../skills/tpm-4-3-prd-source-check/SKILL.md)

### Prompt

```text
Compare a PRD with the inputs it was written from.

PRD: [paste]
Inputs (notes, transcripts, tickets, data): [paste each with a name and date]

List:
1. Every number, date, constraint, regulation, customer claim and named requirement in the PRD that no input supports. Quote it, with its section.
2. Every customer theme, with the count of separate customers behind it and one quote for each, up to five. Mark any theme that rests on one customer.
3. Anything an input says that the PRD leaves out or contradicts.
4. Which of these the PRD doesn't cover: failure behavior, privacy and retention, accessibility, cost per request, what happens when the model refuses or is wrong.
5. The open questions the PRD lists. If it lists none, say so.

Rules:
- "Supported" means you can quote the input. Close doesn't count.
- Don't suggest replacement text.
```

### Checklist

- [ ] The author attached the inputs
- [ ] Every unsupported claim has a source, a decision, or was removed
- [ ] Quotes read for each theme that changes scope
- [ ] Themes resting on one customer dropped or marked
- [ ] The five sections models skip are covered
- [ ] The PRD lists its open questions

## Play 4.4: Write latency, cost-per-request, and refusal requirements into every AI feature's spec.

**When:** while the spec for an AI feature is being written

**Who:** TPM, with product and engineering

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Check the AI section of this spec for five entries.

1. Response time, at a stated percentile.
2. Cost per request, with the margin or budget it comes from.
3. Evaluation pass marks, by category of case.
4. Requests the feature must refuse, with the reply it gives.
5. Cases that go to a person, and how they get there.

For each entry, write PRESENT with a quote, VAGUE with the word that makes it vague, or MISSING.
For 4, list ten requests a real customer of this feature might send that the spec doesn't cover.

Rules:
- Don't propose numbers. Ask the question that would get the number, and say who would know.
- If any entry is VAGUE or MISSING, end with: SPEC GATE: NOT PASSED.

Spec: [paste]
```

### Checklist

- [ ] Response time has a percentile beside it
- [ ] Cost per request traces to a margin or a budget line
- [ ] Pass marks set by category, not as one average
- [ ] Refusals listed with the words the customer will see
- [ ] Handover to a person tested from the customer's side
- [ ] Entries reviewed again after each model or prompt change

## Play 4.5: Run AI conflict checks across competing requirements before work starts.

**When:** every week, at intake

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md)

**Skill:** [`tpm-4-5-requirement-conflicts`](../skills/tpm-4-5-requirement-conflicts/SKILL.md)

### Prompt

```text
Find requirements that can't all be true. Don't resolve them.

PRDs that touch [service / data store / screen]: [paste each with its name and requirement IDs]
Decisions already made: [paste]

Table, one row per conflict:
- the two requirement IDs;
- type: same field, same screen, opposite rule, opposite non-goal, order of work, shared limit;
- a quote from each;
- what you'd need to know to be sure it's a conflict.

Rules:
- Compare every pair that shares a field, endpoint, screen or customer group.
- Mark each row CERTAIN or POSSIBLE.
- Don't report two requirements that only use different words for the same thing.
- End with the pairs you compared, as a count.
```

### Checklist

- [ ] PRDs grouped by the service, data, or screen they change
- [ ] Full PRDs pasted, not summaries
- [ ] Product managers and the TPM decided every CERTAIN row
- [ ] The decision written into both PRDs
- [ ] POSSIBLE rows asked about, with one known false alarm kept as an example

## Play 4.6: Treat an agent-built prototype as a question, and attach a readiness gap list.

**When:** the day a prototype or demo arrives at intake

**Who:** TPM, with the engineering manager

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-4-6-prototype-gap-list`](../skills/tpm-4-6-prototype-gap-list/SKILL.md)

### Prompt

```text
Compare this prototype with our production checklist. Read the code. Don't change it.

Production checklist: [paste]
Prototype: [the repository, with secrets removed]

For each checklist item write:
- MET, PARTLY, or MISSING;
- the file path and line that shows it, or where you looked;
- what would break first for a real customer if it stayed this way.

Then write:
- the one question this prototype answers;
- three questions it doesn't answer, that a viewer of the demo might think it does;
- data in the demo that isn't like production.

Rules:
- No effort estimates. Engineering sizes the work.
- If you couldn't check an item, write NOT CHECKED.
```

### Checklist

- [ ] Secrets removed before an AI session opened the code
- [ ] The question the prototype answers is written in one sentence
- [ ] Each gap marked required for launch or deferrable
- [ ] Required gaps sized by the engineering manager
- [ ] Evaluation results on production-like data attached, or a plan to get them
- [ ] The request went through intake with the gap list attached

## Play 4.7: Put a cost on every change added mid-release, including "one more prompt."

**When:** every time someone asks for a change after work has started

**Who:** TPM

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Draft a change request from this message.

Request, as it was sent: [paste]
Current acceptance criteria: [paste]
Evaluation sets and when each last ran: [paste]
Milestones and dependencies: [paste]

Fill four fields:
1. What changes, in one sentence.
2. Which criteria and evaluation sets it touches, by ID.
3. The work it adds: review, evaluation runs, tests, documentation, support notes. Leave the size blank for engineering.
4. Which milestones or dependencies it could move.

Then write the choice for the requester: this change now with what moves, or the change in [next release].

Rules:
- If it edits a prompt or changes a model, always include a full evaluation run.
- Don't estimate days. Don't say it's small.
```

### Checklist

- [ ] The request is written down, even when it was made in a hallway
- [ ] Engineering filled in the size
- [ ] Prompt and model changes include a full evaluation run
- [ ] The requester chose between now and a dated alternative
- [ ] The cost was added to this release's list of late changes

## Play 4.8: Write decision records and data contracts before multi-team work starts.

**When:** before two or more teams start on the same program

**Who:** TPM, with the team leads

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Find the shared choices these teams haven't written down.

Designs or PRDs from each team: [paste with team names]
Decision records we already have: [paste]

List every choice that more than one team will depend on: library, message format, ID format, time zone, error format, retry rule, data ownership, which data may train or test a model, what retrieval may read.

For each:
- what each team assumes today, quoted, or NOT STATED;
- whether an existing record covers it;
- the decision needed, as a question, and which role should make it.

Rules:
- Don't recommend an option.
- Put choices where two teams assume different things first.
```

### Checklist

- [ ] One record per shared choice: context, choice, consequences, options rejected
- [ ] One contract per shared dataset: owner, schema, freshness, personal-data fields, retention, allowed uses
- [ ] Training, retrieval, and evaluation uses each allowed or refused by name
- [ ] Records linked from the files each team's agents load
- [ ] An agent's change that contradicts a record fails review

## Play 4.9: Check accessibility, localization, and platform parity at the spec.

**When:** while the spec is being written, then at each release

**Who:** TPM, with design

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Turn these requirements into checks someone can observe.

Spec: [paste]
Platforms: [paste]
Languages: [paste]

Write three lists:
1. ACCESSIBILITY: each check as "a person using [keyboard / screen reader / zoom / captions] can [action] and gets [result]".
2. LANGUAGE: for each language, which screens, messages and AI answers need checking, and who reads that language on our side, or NOBODY NAMED.
3. PLATFORM: a table of feature by platform, marked same, different, or later, quoting the spec. Write NOT STATED where it's silent.

Rules:
- Don't assume the AI part behaves the same in every language.
- No general advice. Every line names a screen or an action in this spec.
```

### Checklist

- [ ] Accessibility requirements written as observable checks
- [ ] Automated accessibility checks run in the pipeline, with a person testing what they can't
- [ ] The build fails on text written straight into code
- [ ] An evaluation set exists for each supported language, read by someone fluent
- [ ] Parity table attached to the launch plan

## Play 4.10: Approve an AI program on a business case that names the non-AI option and the stop condition.

**When:** before an AI program gets people or budget

**Who:** PMO lead, with the sponsor and finance

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md)

### Prompt

```text
Challenge this business case. You're reviewing it for the person who signs.

Draft case: [paste]
Figures with sources: [paste]

Check and report:
1. Is the problem stated as a number with a source and a date?
2. Is there a non-AI option that a sensible person would consider, compared on the same measure? If not, suggest two.
3. Is running cost included for every option: usage, people who review answers, keeping test cases current, support?
4. At what success rate does the AI option pay back its extra build cost, over the non-AI option, in the payback time finance allows? Set out the formula and the inputs, and leave the result for a spreadsheet.
5. Is there a stop condition with a number, a date and a named person?
6. List every assumption that would change the decision if it were 20% worse.

Rules:
- Use only the figures I gave. Write MISSING where one is needed.
- Don't tell me whether to approve it.
```

### Checklist

- [ ] The problem has a number, a source, and a date
- [ ] Do nothing, the best non-AI option, and the AI option compared on one measure
- [ ] Running cost includes the people who check answers
- [ ] Break-even computed in a spreadsheet, with the extra build cost in it, and checked by finance
- [ ] Payback time set by finance, and the stop condition at or above the break-even
- [ ] Stop condition has a number, a date, and one decider
- [ ] The person who owns the benefit after launch is named
- [ ] The page says which parts run to a fixed plan and which run as experiments

## Play 4.11: Tier intake so strategic programs and single-team changes take different paths.

**When:** at every request, with the tier rules reviewed each quarter

**Who:** PMO lead

**Use with:** [Spec readiness checklist](../program/spec-readiness-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-4-11-intake-tier`](../skills/tpm-4-11-intake-tier/SKILL.md)

### Prompt

```text
Propose an intake tier for this request.

Intake form: [paste]

Answer each question YES, NO or CAN'T TELL, with the words from the form that decide it:
1. Does it cross team lines, or need a dependency contract?
2. Does it add an AI feature, give an existing one a new job or new users, add a model vendor, or send new customer data to a model?
3. Does it touch payment, identity or personal data?

Tier:
- TOP: yes to 2 or 3.
- CROSS-TEAM: yes to 1 only.
- SINGLE-TEAM: no to all three.
- ASK: any CAN'T TELL. Write the one question to send back.

Rules:
- A prompt edit that keeps the feature inside its approved purpose is SINGLE-TEAM. Quote the approved purpose.
- Don't lower a tier because the request says it's small or urgent.
```

### Checklist

- [ ] Every answer quotes the form
- [ ] A person confirmed every top-tier request
- [ ] A sample of the lower tiers checked each month for requests that should have been higher
- [ ] Each tier has a published path, reviewers, and turnaround
- [ ] The intake tier kept apart from the release tier

## Play 4.12: Keep AI experiments apart from committed deliveries, with exit criteria set before they start.

**When:** before an AI experiment starts, and on its last day

**Who:** PMO lead

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Write a one-page experiment card. Ask me for anything missing before you write it.

I will give you: the idea, who asked, the data available, and the deadline.

The card has:
- Question: one sentence that can be answered yes or no.
- Test cases: which set, how many, who scores them.
- Pass mark: the score, by category, agreed before the start.
- Cost limit: tokens, compute and people.
- Last day, and who decides on that day.
- If it passes: which intake tier it enters, with what evidence.
- If it fails: what we'll have learned, and what we won't build.

Rules:
- No launch date on the card.
- If I give a pass mark with no reason, ask where it came from.
- One extension at most, and the card says who can grant it.

Idea: [paste]
```

### Checklist

- [ ] Pass mark and test cases agreed before the first result was seen
- [ ] Cost limit set, with an alert before it's reached
- [ ] Experiment kept off the committed roadmap and out of dependency contracts
- [ ] Decision made on the last day by the named person
- [ ] At most one extension
- [ ] Results attached to the intake request if it moved forward
