# Chapter 5: Dependencies and Vendors

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 5.1: Check every interface change against the contract, and let agents open the consumer migrations.

**When:** on every pull request that touches an interface

**Who:** TPM, with the platform team

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-1-interface-change-notice`](../skills/tpm-5-1-interface-change-notice/SKILL.md)

### Prompt

```text
Draft a change notice for a breaking interface change.

Diff of the interface file: [paste]
Registered consumers: [paste]
Code search results for the changed fields or endpoints: [paste]

Write:
1. What changes, field by field: old, new, and whether old callers will fail or silently get a different value.
2. Who is affected: each consumer, with the file and line that uses it.
3. Consumers on the register with no match in the search, marked CONFIRM.
4. The steps: add the new version, move consumers, remove the old one. Leave all dates blank.
5. A test each consumer can run to show it has moved.

Rules:
- Silent changes, such as a new unit, time zone or default, go first.
- Don't say a consumer is safe because the search found nothing.
```

### Checklist

- [ ] The breaking-change check runs on every pull request, whoever opened it
- [ ] Notice sent to every registered consumer, with file and line
- [ ] One migration change per consumer repository, reviewed and merged by that team
- [ ] Old interface removed only when the registry and the traffic both show no callers
- [ ] Internal-only interfaces registered as internal

## Play 5.2: Write each dependency as a contract an agent can check.

**When:** the day you find a dependency, then every week

**Who:** TPM

**Use with:** [Dependency contract template](../program/dependency-contract-template.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Turn these notes into dependency contract rows.

Notes, emails or tickets: [paste with dates]

One row per dependency: ID, deliverable, interface file and version, providing team, owner there, consuming team, owner here, date committed by the provider, who said it and when, needed-by date, cost of a week's delay, fallback.

Rules:
- Fill the committed date only if someone on the providing team stated it. Quote them. Otherwise write UNCONFIRMED.
- Never fill an owner, a cost, or a date from your own reasoning. Write ASK [team].
- A fallback is an action, such as "ship behind a flag with the old flow". "Monitor closely" isn't one.
- List anything in the notes that sounds like a dependency and has no providing team.
```

### Checklist

- [ ] Deliverable, interface file, both dates, cost of delay, fallback, both owners, and the day the provider last confirmed its date filled
- [ ] Committed date came from the providing team in writing
- [ ] Cost of delay came from the product owner
- [ ] Slack computed, with anything under five days flagged
- [ ] Fallback is an action somebody has agreed to take
- [ ] Stored as tracker fields, not in a document

## Play 5.3: Generate stubs from the registered contract, so consumer teams can start before the provider ships.

**When:** the day both teams agree on the interface and the code isn't ready

**Who:** engineering teams, at the TPM's request

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-3-contract-stubs`](../skills/tpm-5-3-contract-stubs/SKILL.md)

### Prompt

```text
Generate a mock server from this interface file for [mock tool].

Interface file, registered version [x]: [paste or path]

Include:
- one normal response per endpoint;
- every error the file defines;
- one slow response and one timeout;
- an empty list, a missing optional field, and the longest value each field allows.

Then write contract tests that run unchanged against this mock and against the real service.

Rules:
- Use only what's in the interface file. If it doesn't define an error, don't invent one. List it as a question for the provider.
- Put the interface version in the mock's name and in a response header.
```

### Checklist

- [ ] Mock generated from the registered version, with the version visible in it
- [ ] Same contract tests pass against the mock and the provider
- [ ] Mock regenerated whenever the version changes
- [ ] Consumer's use of the mock sits behind a flag
- [ ] Removal of the mock has an owner and a date

## Play 5.4: Escalate a dependency by rule while there's still slack, with its cost of delay.

**When:** every morning, from the contract fields

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-4-dependency-triggers`](../skills/tpm-5-4-dependency-triggers/SKILL.md)

### Prompt

```text
Check dependency contracts against four triggers. Today is [date].

1. Slack under 5 working days, and the provider's work hasn't started.
2. No confirmation of the date in 14 calendar days.
3. The provider's date moved past the needed-by date.
4. The committed date passed without delivery.

Contracts, with slack already computed: [paste]

For each one that trips:
- trigger number, dependency ID, both dates, slack, and cost per week from the contract;
- the programs and milestones behind it, from the links I pasted;
- a message of at most six lines to the person the trigger names, with one question and a reply-by time.

Rules:
- If the cost field is empty, write COST MISSING and draft a message to the product owner too.
- State facts. No blame, and no words like urgent or critical.
- Don't send anything.
```

### Checklist

- [ ] Triggers checked every morning
- [ ] You talked to the providing team before escalating
- [ ] Escalation sent the same day, with the cost per week
- [ ] One question, one reply-by time
- [ ] Decision and outcome logged
- [ ] Providers that slip most reviewed at the next planning cycle

## Play 5.5: Run platform migrations and shared-library upgrades as programs, with agents opening the change in every repository.

**When:** at the start of a migration, then every week until it's done

**Who:** TPM, with the platform team

**Schedule:** yes, once it has worked by hand

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-5-migration-tracker`](../skills/tpm-5-5-migration-tracker/SKILL.md)

### Prompt

```text
Sort repositories for a migration from [old version] to [new version].

Migration guide: [paste]
Repositories with their use of the old version, owner and last deployment: [paste]

Place each one:
- MECHANICAL: only changes the guide describes step by step. Name the steps.
- NEEDS A PERSON: uses something the guide doesn't cover. Quote the code.
- NOT USED: no deployment in 180 days. Ask the owner before doing anything.
- CAN'T TELL: say what's missing.

Then suggest an order: one low-risk repository first, then those that others depend on.

Rules:
- No effort estimates.
- Nothing is MECHANICAL if the repository has no tests. Put it under NEEDS A PERSON and say why.
```

### Checklist

- [ ] Every repository on the list, with an owner
- [ ] One repository finished end to end before agents open the rest
- [ ] Each owning team reviews and merges its own change
- [ ] Status kept per repository: merged, blocked, needs a person
- [ ] End-of-support date announced, with the escalation rule
- [ ] Old version removed, not left running for the last two teams

## Play 5.6: Have agents watch partner and vendor API changelogs, and open a ticket that names the affected code.

**When:** a daily check, with a sample reviewed each month

**Who:** TPM, with the platform team

**Schedule:** yes, once it has worked by hand

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-6-vendor-changelog-watch`](../skills/tpm-5-6-vendor-changelog-watch/SKILL.md)

### Prompt

```text
Match a provider notice to our code.

Notice, with its link and date: [paste]
Version of the API we call: [x]
Code search results for each endpoint, field or parameter the notice names: [paste]

Write a ticket:
- what changes, quoted from the notice;
- the deadline, quoted, or NO DATE GIVEN;
- files and lines affected;
- what a customer would see if we did nothing;
- what you searched for, so a person can check what you missed.

Rules:
- If nothing matched, still write the ticket and mark it CHECK THE SEARCH.
- Don't change code.
```

### Checklist

- [ ] Every outside API on the dependency table, with its feed and version
- [ ] Notices go to a team address, not to one person
- [ ] Tickets list the search terms used
- [ ] Changes with a deadline are on the program plan
- [ ] Five notices a month checked by a person for missed code

## Play 5.7: Put the model provider and other AI vendors on the program plan as dependencies.

**When:** as soon as a program plans an AI feature, then each month

**Who:** TPM

**Use with:** [Dependency contract template](../program/dependency-contract-template.md) · [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Build dependency rows for the outside AI services in this design.

Design: [paste]
Provider pages I've copied today (limits, support dates, terms): [paste each with its link and date]

For each service: what we depend on, API and model version, limits that apply to us, published support or retirement date, where data is processed, how long it's kept, our internal owner, the tested fallback.

Rules:
- Use only the pages I pasted. If something isn't there, write NOT FOUND. Don't use what you remember about a provider.
- Put the date you were given beside each limit and price.
- If the fallback has never been tested, write FALLBACK NOT TESTED.
```

### Checklist

- [ ] Model provider, vector database, and evaluation service each have a row
- [ ] Exact model version, not a model family
- [ ] Rate limits and support dates read on the provider's page this month
- [ ] Internal owner reads the provider's notices
- [ ] Fallback tested, with the date
- [ ] Vendor passed the AI intake before the plan depended on it

## Play 5.8: Put the documents and data behind a retrieval-based AI feature on the plan, with owners and a refresh schedule.

**When:** before anyone builds the first index, then at every content change

**Who:** TPM, with the documents' owners

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-5-8-retrieval-source-review`](../skills/tpm-5-8-retrieval-source-review/SKILL.md)

### Prompt

```text
Review the sources behind an AI feature that answers from our documents.

Source list (name, owner, last update, number of documents): [paste]
Ten real questions customers asked: [paste]
The passages the feature retrieved for each: [paste]

Report:
1. Sources with no owner, or not updated in [12] months.
2. Questions answered from an out-of-date passage. Quote it with its date.
3. Questions where two passages disagree. Quote both.
4. Questions with no useful passage.
5. Passages that contain personal data or look internal.

Rules:
- Judge the passages, not the final answer.
- Name the document for every finding, so its owner can fix it.
```

### Checklist

- [ ] Every source has an owning team that knows the feature reads it
- [ ] Refresh schedule set, and who to tell before a change
- [ ] Index versioned, so a release records what could be read
- [ ] Test cases exist for each major source
- [ ] Personal and internal documents kept out before indexing

## Play 5.9: Replace spreadsheet trackers with a registry of API and schema contracts.

**When:** once to set up, then at every new interface and each quarter

**Who:** PMO lead, with the platform team

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-5-9-consumer-list`](../skills/tpm-5-9-consumer-list/SKILL.md)

### Prompt

```text
Build a first consumer list for one interface.

Interface file: [paste]
Code search across repositories: [paste]
Traffic by caller for the last 30 days, if we have it: [paste]

Table: consumer, repository, file and line, calls in 30 days, owner if known, confidence.

Rules:
- CONFIRMED needs both code and traffic. CODE ONLY and TRAFFIC ONLY are separate labels.
- A caller in the traffic with no match in the code goes at the top. Someone uses this that we don't know about.
- Leave the owner blank if I didn't give it.

Then write a two-line message to each owner asking them to confirm or correct their row.
```

### Checklist

- [ ] Interfaces on the critical path registered first
- [ ] Each consumer team confirmed its row
- [ ] Callers found only in traffic traced to a team
- [ ] Registration is part of done for a new interface
- [ ] Agents can read the registry before they change an interface
- [ ] Old spreadsheet closed, with a link to the registry

## Play 5.10: Show leaders which programs a slipping dependency will hit.

**When:** whenever a dependency's date moves, and before each steering meeting

**Who:** PMO lead

### Prompt

```text
Explain an impact that has already been computed.

Dependency that moved: [ID, old date, new date]
Computed chain, one row per step, with slack before and after: [paste]

Write for a leader with two minutes:
1. One sentence: what moved, and by how many days.
2. Which launches move, with old and new dates, in date order.
3. Which launches don't move, and the slack that absorbs it.
4. The one decision that would change this, who makes it, and by when.

Rules:
- Every program you name must be in the chain. Every number must be copied from it.
- Don't add causes or reassurance.
```

### Checklist

- [ ] Chain computed by a query, not by the AI session
- [ ] Every program in the summary appears in the computed chain
- [ ] Launches that don't move are named too
- [ ] The decision has one owner and a date
- [ ] View updated the day a date changes

## Play 5.11: Hold AI vendors, delivery partners, and contractors to written service levels.

**When:** each month with every vendor, and at every renewal

**Who:** PMO lead, with procurement

**Skill:** [`tpm-5-11-vendor-monthly-review`](../skills/tpm-5-11-vendor-monthly-review/SKILL.md)

### Prompt

```text
Prepare a one-page monthly review for [vendor].

Agreed service levels: [paste]
Our measurements this month and last month, already computed: [paste]
Open issues: [paste]

Write:
1. A table: service level, agreed, measured, met or missed, months missed in a row.
2. For each miss: what it did to our program, from the issues list.
3. Three questions for the vendor, each about a miss or a change in the trend.
4. Anything we measure that has no agreed level, and anything agreed that we don't measure.

Rules:
- Use our measurements, not the vendor's status page. If only the vendor's number exists, mark it THEIRS.
- No adjectives about the vendor.
```

### Checklist

- [ ] Service levels written for every vendor on a critical path
- [ ] Measured from our own logs
- [ ] Partner's AI tools and the data they may see listed in writing
- [ ] Partner's changes pass the same gates as our own
- [ ] Contractors' access ends on the contract date
- [ ] Second month missed in a row handled as a dependency at risk
- [ ] Model and version recorded in the contract register

## Play 5.12: Bring AI vendors and models in through one review path.

**When:** every time a team asks for a new AI tool, model, or vendor

**Who:** PMO lead, with security, privacy, legal, and procurement

**Use with:** [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md)

### Prompt

```text
Pre-fill our AI intake form from the vendor's own documents.

Form questions: [paste]
Vendor documents (terms, security page, data policy, pricing), each with its link and date: [paste]

For each question:
- the answer, quoted, with the document and section;
- or NOT STATED, with the question to send the vendor;
- mark CONFLICT if two documents disagree, and quote both.

Pay attention to: training on our data, how long prompts and outputs are kept, where processing happens, subcontractors, notice before a model retires, and what we can take with us if we leave.

Rules:
- Marketing pages don't count as an answer. Use terms, policies or signed documents.
- Don't say whether to approve.
```

### Checklist

- [ ] One form, sent to security, privacy, legal, and procurement on the same day
- [ ] Every answer quotes a vendor document
- [ ] Data classes the tool may see written into the approval
- [ ] Approval has an end date (Play 3.5)
- [ ] Approved list published where teams look for tools
- [ ] Turnaround measured, and met

## Play 5.13: Find the one model that would take down five programs at once.

**When:** each quarter, and the hour a provider's notice or outage arrives

**Who:** PMO lead, with the platform team

**Skill:** [`tpm-5-13-shared-model-map`](../skills/tpm-5-13-shared-model-map/SKILL.md)

### Prompt

```text
Group our model use so I can see what would fail together.

Usage export from billing or the gateway (key, model version, provider, region, account, calls, tokens per minute at peak): [paste]
Which feature or agent each key belongs to: [paste]
Fallback for each feature: [paste]

Report:
1. Groups by provider, model version, region and account. For each: the features, internal agents and pipeline steps in it.
2. Keys with use and no owner.
3. For each group, where its fallbacks point, and the total peak tokens per minute that would arrive there.
4. Features with no fallback, or whose fallback is in the same group.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Don't rank features by importance. The sponsor does that.
```

### Checklist

- [ ] Map built from billing or gateway logs
- [ ] Every key has an owner, or is switched off after its user is found
- [ ] Features that share an account, and so a rate limit, are known
- [ ] Fallback demand added up and compared with the second provider's limit
- [ ] Sponsor ranked which features move first
- [ ] Map has one owner and was refreshed this quarter

## Play 5.14: Run a week with the agents switched off, and see which dates move.

**When:** twice a year, never in a release week or a freeze

**Who:** PMO lead, with the release manager

### Prompt

```text
Help me run a tabletop drill. For five working days, no coding agents and no AI sessions are available.

Current plan with the critical path: [paste]
Weekly output with agents, and an estimate without, by team: [paste]
Tasks the PMO and release team give to AI today: [paste]

Produce:
1. The critical-path items affected, with the items lost in the week and the formula for the days to recover. Leave the sums to a spreadsheet.
2. For each AI task: who could do it by hand, what document they'd need, and what access they'd need. Write NOBODY NAMED where that's true.
3. Five questions to ask in the room, hardest first.
4. A half-day live test on one low-risk program: what to pause, what to watch, and when to stop.

Rules:
- Don't assume people still remember a manual process. Ask who last did it, and when.
```

### Checklist

- [ ] Tabletop held with engineering and release managers
- [ ] Critical path redated without agents, with the days written in the risk log
- [ ] Live half-day run on a low-risk program, with a stop rule
- [ ] Credentials paused by the people who own them
- [ ] Missing documents and agent-only access fixed before the next drill
- [ ] Not held in a release week or a change freeze
