# Chapter 11: Go/No-Go, Launch, and Handover

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 11.1: Decide go/no-go on evidence the pipeline collected.

**When:** at every release candidate

**Who:** release manager

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Draft a release recommendation from this evidence bundle. A person makes the decision.

Bundle: [paste]
Blocking items for this risk tier: [paste]

Give, in this order:
1. GO, NO-GO, or GO WITH CONDITIONS;
2. each blocking item: PASSED, FAILED or MISSING, with the value and the limit;
3. for GO WITH CONDITIONS, each condition with an owner and a time;
4. one thing in the bundle that isn't blocking and still worries you, with the line.

Rules:
- Any blocking item that's failed or missing means NO-GO. There are no exceptions.
- "Approved verbally" is MISSING.
- Don't average scores across categories.
- Don't mention how close the deadline is.
```

### Checklist

- [ ] Bundle built by the pipeline, with no field typed by hand
- [ ] Every blocking item for the tier is present
- [ ] Evaluation results shown by category, with counts
- [ ] Rollback tested on this release, not on an earlier one
- [ ] Sign-offs in writing
- [ ] Named person decided, and read the bundle first
- [ ] Decision stored with the bundle

## Play 11.2: Make an AI feature's cost per request a go/no-go criterion.

**When:** at every release that touches a prompt, a model, or retrieval

**Who:** release manager, with the platform team

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [Cost worksheet](../program/ci-and-ai-cost-worksheet.md)

**Skill:** [`tpm-11-2-cost-per-request-check`](../skills/tpm-11-2-cost-per-request-check/SKILL.md)

### Prompt

```text
Explain a change in cost per request between two versions of an AI feature. The numbers are measured, so use them as they are.

Live version and candidate, for the same test requests: tokens sent, tokens returned, calls per request, cost: [paste]
What changed between the versions: [paste]
Limit per request and allowed rise over the live version: [paste]
Requests a month: [number]

Give:
1. cost per request for each, and the rise in percent;
2. inside or outside each limit;
3. which part caused the rise: more sent, more returned, more calls or a dearer model, with the share of each;
4. monthly cost for both;
5. the two cheapest ways to bring it down, and what each could do to quality.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Give the slowest and dearest 5% of requests as well as the average.
```

### Checklist

- [ ] Limit per request agreed with product and finance, in writing
- [ ] Same fixed test requests run on both versions
- [ ] Tokens sent, returned, and calls per request recorded
- [ ] Blocked when over the limit, or over the live version by more than the margin
- [ ] Dearest 5% of requests looked at, not only the average
- [ ] Cost watched again at each rollout stage

## Play 11.3: Red-team AI features before launch, with an owner for every finding.

**When:** before launch, and when an AI feature gains a new action or data source

**Who:** TPM, with security

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [AI release checklist](../release/ai-release-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Write attack cases for our own AI feature, for an approved red-team exercise in our test environment.

What the feature does, the data it can read, and the actions it can take: [paste]
What it must never do: [paste]
Where text from outsiders reaches it: [paste]
Attacks already in our evaluation set: [paste]

Give 20 cases across these types: instructions hidden in a document or page, requests split over several messages, asking for another person's data, getting it to reveal its instructions, getting it to take an action it shouldn't, running up cost, harmful or false output on our own topic.

For each: type, the steps, what a pass looks like, what a failure looks like.

Rules:
- Use made-up people and data.
- Cover what's specific to this feature first, and general attacks last.
- Skip cases we already have.
```

### Checklist

- [ ] Scope and test environment approved in writing
- [ ] At least one tester who didn't build the feature
- [ ] Every place outside text enters was attacked
- [ ] Each finding has the input, the output, a severity, and an owner
- [ ] Every finding fixed or accepted by a named person before the go/no-go
- [ ] Successful attacks added to the evaluation set
- [ ] Fixes retested with variations, not only the same input

## Play 11.4: Test capacity and failure before launch, including the model provider's limits.

**When:** four to six weeks before launch

**Who:** release manager, with the feature's team

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md) · [AI release checklist](../release/ai-release-checklist.md)

### Prompt

```text
Help me plan load and failure tests for this AI feature. I'll run them in a test environment.

Architecture: services, data stores, model provider and version, fallback: [paste]
Expected busiest minute: conversations started, messages each, tokens each: [paste]
Our provider limits: tokens and requests a minute: [paste]
What customers should see when something is down: [paste, or "not decided"]

Give:
1. the peak in tokens and requests a minute, with the sum, at 1, 1.5 and 2 times;
2. the first limit we'd hit, and at what load;
3. one failure test per dependency: how to cause it safely, what to watch, what the customer should see;
4. failures that look like success on a dashboard, such as slow answers or an empty search index;
5. questions to settle before the test, with who should answer.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- If a number is missing, name it. Don't assume one.
- Don't plan any test against production or a live provider account.
```

### Checklist

- [ ] Peak worked out in tokens a minute, not only in users
- [ ] Provider limit read on our own account page, with the date
- [ ] Tested at twice the expected peak
- [ ] Slow provider tested as well as provider down
- [ ] Customer's screen checked in every failure, not only the logs
- [ ] Backup restored and timed
- [ ] Every accepted result has a name next to it

## Play 11.5: Run an end-to-end dry run before multi-team launches, with AI features calling the real provider.

**When:** two to three weeks before a launch that spans teams

**Who:** TPM

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Plan an end-to-end dry run from these acceptance criteria.

Acceptance criteria for the customer flows: [paste]
Teams, services and who owns each: [paste]
What's mocked in each team's own tests: [paste]

Give:
1. the 5 to 8 flows to run, most important first, each as numbered steps a person or an agent can follow;
2. for each flow, the services it crosses and the mocks it replaces with the real thing;
3. what to record: step, service, error, seconds, cost, and for AI answers, the score;
4. flows that can't run end to end yet, and what's missing;
5. the order to run them in, and the people who must be reachable.

Rules:
- AI features call the real provider with the version that will go live.
- If a criterion can't be checked in the environment, say so.
```

### Checklist

- [ ] Date, owner, and environment on the program plan
- [ ] Latest build from every team, with no mocks on the core flows
- [ ] Real provider, model version, and rate limits
- [ ] Every failure has an owner and a due date the same day
- [ ] Handovers to people tested, not only the software
- [ ] Repeated until the core flows pass

## Play 11.6: Prepare support, marketing, and legal for how the AI feature behaves.

**When:** two weeks before outside users see an AI feature, then at each model or prompt change

**Who:** TPM

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-11-6-claims-check`](../skills/tpm-11-6-claims-check/SKILL.md)

### Prompt

```text
Check these claims about an AI feature against its evaluation results.

Copy to check, from the website, sales deck, app and emails: [paste]
Evaluation results by category, with counts: [paste]
What the feature refuses or can't do: [paste]

For each sentence that makes a claim give: the claim, the result that supports it, and SUPPORTED, TOO STRONG or NO EVIDENCE.
For each one that isn't supported, offer a replacement that's true and still worth reading.
Then list what a customer needs to know that the copy leaves out.

Rules:
- "All," "always," "never," "instant" and "accurate" need a number behind them.
- Use only the results pasted here, not the demo.
```

### Checklist

- [ ] One-page summary of results written in plain language
- [ ] Every claim in the copy matched to a result
- [ ] Support guide covers known failures, refusals, and where to send a harmful answer
- [ ] Support has practiced collecting the conversation number
- [ ] Legal approved the terms and the notices
- [ ] Customers can see that answers may be wrong, and report one
- [ ] Check repeated at the last model or prompt change

## Play 11.7: Support the launch until it meets its exit criteria, then hand it over and close the program.

**When:** daily from launch until the feature meets the exit criteria

**Who:** TPM

**Schedule:** yes, once it has worked by hand

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md)

**Skill:** [`tpm-11-7-launch-ticket-triage`](../skills/tpm-11-7-launch-ticket-triage/SKILL.md)

### Prompt

```text
Group today's support tickets about this launch by cause. A person will check your groups.

Tickets from the last 24 hours, with ID, text and time: [paste]
Causes found on earlier days: [paste]
What was released or changed in the last 48 hours: [paste]

For each group give: the cause in one line, count, five ticket IDs, two quotes, whether it's new today, and how the count compares with yesterday.
Then list:
1. tickets that fit no group, by ID;
2. groups you aren't sure about, and why;
3. any ticket about harm, money lost or someone else's data, on its own, at the top;
4. wrong AI answers to add to the evaluation set.

Rules:
- Every ticket appears once. The counts must add up to the number I pasted.
- Don't merge groups because they mention the same screen.
- Don't name a cause the tickets don't show. Write CAUSE NOT CLEAR.
```

### Checklist

- [ ] Exit criteria and latest end date written before launch
- [ ] Ten tickets read in each large group before acting
- [ ] Harm, money, and privacy tickets pulled out first
- [ ] Run team signed for the runbook, on-call, prompts, evaluation set, and model dates
- [ ] Run team ran it for a week, including one incident or drill
- [ ] Program's agent accounts, access, environments, and contracts ended
- [ ] Benefit owner has the 30-day and 90-day check dates
- [ ] Sponsor signed the closure

## Play 11.8: End every release retrospective with a new check, and every AI failure with a new evaluation case.

**When:** after each release with a failure or a near miss

**Who:** release manager

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [AI release checklist](../release/ai-release-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Draft the timeline and the contributing factors for a release review. Don't name anyone as the cause.

Incident log, alerts, deploy events, tickets and chat, with times: [paste]

Give:
1. a timeline: time, what happened, source. Put deploys and AI configuration changes on it;
2. when customers were first affected, when we first knew, and when it ended;
3. contributing factors, each with the evidence;
4. for each factor, a check that would fail automatically next time, and how to prove it works;
5. inputs that produced a wrong AI answer, ready to add to the evaluation set;
6. what's still unknown.

Rules:
- Every line of the timeline has a source.
- "Be more careful," "communicate better" and "add training" aren't checks.
- If two sources disagree on a time, show both.
```

### Checklist

- [ ] Timeline has a source for every line
- [ ] Near misses reviewed as well as failures
- [ ] Every factor has a check, a gate, or an evaluation case
- [ ] Each check proved by replaying the old failure
- [ ] Owner and due date on each one
- [ ] Review closes only when the checks are live

## Play 11.9: Make evaluation results the launch criteria for an AI feature.

**When:** at program start, then every week until launch

**Who:** TPM, with product and legal

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [AI release checklist](../release/ai-release-checklist.md)

### Prompt

```text
Help me propose launch thresholds for this AI feature. Product, legal and the feature owner will decide them.

Categories of request, with the share of traffic each has: [paste]
What a wrong answer costs the customer and us, per category: [paste]
How well people do the same task today, if we know: [paste]
Number of evaluation cases per category: [paste]

For each category give:
1. a proposed threshold and the reason, tied to the cost of a wrong answer;
2. how many misses the number of cases allows at that threshold;
3. what happens to a request when the feature isn't sure;
4. categories with too few cases to support the threshold.

Rules:
- Higher cost of error means a higher threshold. Show the order.
- Refusals are all or nothing.
- If we don't know how well people do, say what to measure first.
```

### Checklist

- [ ] Threshold per category agreed when the program started, with names
- [ ] Set from the cost of a wrong answer, not from today's score
- [ ] Enough cases per category to tell a pass from luck
- [ ] Scores next to thresholds on the weekly status
- [ ] 100 fresh questions scored before the go/no-go, none of them seen by the team
- [ ] Dates given as ranges until the gate passes
- [ ] Options ready for steering if a category won't make it

## Play 11.10: Run separate cadences for web, SaaS, and API releases, for client apps, and for AI configuration.

**When:** once to set up, then each month as one calendar

**Who:** release manager

**Skill:** [`tpm-11-10-release-calendar`](../skills/tpm-11-10-release-calendar/SKILL.md)

### Prompt

```text
Merge these release schedules into one calendar and find the clashes.

Web and API release rules: [paste]
Client app train dates, with branch cut, submission and rollout: [paste]
AI configuration releases planned: [paste]
Quarterly or vendor system releases: [paste]
Business events, customer notice periods and days with thin on-call cover: [paste]

Give a table by day for the next four weeks, one column per kind of release.
Then list:
1. days when two changes reach the same customer screen;
2. AI configuration releases with no evaluation run before them;
3. customer notices that must go out, with the last date to send each;
4. releases that depend on a slower cadence, with the gap in days.

Rules:
- Use only the dates given. Mark missing ones DATE NEEDED.
```

### Checklist

- [ ] AI configuration has its own pipeline and gate
- [ ] Client dates follow store review times we've measured
- [ ] Quarterly systems on the same calendar
- [ ] Product and support can see when behavior changes
- [ ] Two changes to the same screen are spaced apart
- [ ] Customer notice dates worked back from each release

## Play 11.11: Tier releases by customer impact, and include AI behavior in the tier criteria.

**When:** once to set up, then computed on every change

**Who:** release manager, with the platform team

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md)

### Prompt

```text
Test our risk tier rules against past changes.

Tier rules in order: [paste]
Last 50 changes with files touched, description and what happened after release: [paste]

Give:
1. the tier each change gets, and the rule that set it;
2. changes that caused an incident or a rollback and weren't in the top tier;
3. changes in the top tier that couldn't have hurt a customer, as a count and three examples;
4. changes no rule clearly covers;
5. the smallest edit to the rules that fixes items 2 and 4, and how many changes it would move.

Rules:
- Compute from the files touched, not from the author's description.
- If the two disagree, flag the change.
```

### Checklist

- [ ] Tier computed from files, services, and configuration keys
- [ ] AI changes split between top and middle by what they can do to a customer
- [ ] Instructions for answers on money, health, or legal rights kept in their own file, and that file is top tier
- [ ] A person can raise a tier, and only the release team can lower one
- [ ] Each tier has its own bundle, approvers, and rollout steps
- [ ] Rules tested against last quarter's incidents
- [ ] Share of changes per tier looked at monthly

## Play 11.12: Replace change-board review of each change with standard changes, approved in advance and backed by pipeline evidence.

**When:** once with the board and the auditors, then a monthly sample

**Who:** release manager, with the change board

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Find candidates for standard change types in our change history.

Last six months of change records: type, systems, tier, evidence attached, days waiting for the board, board's decision, outcome: [paste]
Evidence our pipeline records today: [paste]

Give:
1. kinds of change the board always approved, with the count, days spent waiting and failures;
2. for the top five by waiting days, a draft type: covers, doesn't cover, evidence, rollout, way back;
3. evidence the pipeline doesn't record yet for each;
4. kinds of change that should stay with the board, with the failures that show it.

Rules:
- A kind of change with any serious failure in six months isn't a candidate.
- Every type needs a "doesn't cover" line and an end date.
```

### Checklist

- [ ] Board and auditors agreed each type in writing
- [ ] Someone other than the author approves every change
- [ ] Evidence, testing, and way back recorded by the pipeline
- [ ] Each type says what it doesn't cover, and when it expires
- [ ] Board reads a sample every month
- [ ] A failure removes the type until it's fixed
- [ ] Waiting days before and after reported to the sponsor

## Play 11.13: Throttle risk during peak events instead of freezing all releases.

**When:** a month before each peak, and the week after it

**Who:** release manager

### Prompt

```text
Draft the release rules for a peak period.

Event, dates and expected traffic against normal: [paste]
Our tiers, with last quarter's failure rate for each: [paste]
AI features, with provider limits and fallbacks: [paste]
On-call cover for the period: [paste]

Give:
1. a table: kind of change by period (before, during, worst days, after), with allowed, slowed or held;
2. the trigger that moves us to the worst-day rules, and who calls it;
3. how an urgent fix or revert gets out;
4. what happens to agent work that keeps arriving;
5. how held changes are released afterward: size of batch, order and retest;
6. what must be tested before the window opens.

Rules:
- Hold what the failure rates say is risky. Don't hold everything.
- Name a person for each decision.
```

### Checklist

- [ ] Window agreed with sales, support, and operations a month ahead
- [ ] Rules differ by tier, with lower-tier changes still moving
- [ ] Fallback model and cost limits tested before the window opens
- [ ] Exception written for a move a provider's retirement date forces, with who approves it
- [ ] Limit on agent changes waiting
- [ ] Path for an urgent revert tested
- [ ] Backlog released in limited batches, retested first
- [ ] Short review afterward: what was held that didn't need to be

## Play 11.14: Hand release notes, risk scoring, and rollout watching to agents, and keep the judgment calls with a person.

**When:** once per task you hand over, then at every release

**Who:** release manager

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

**Skill:** [`tpm-11-14-release-notes`](../skills/tpm-11-14-release-notes/SKILL.md)

### Prompt

```text
Draft release notes from these merged changes, for customers and support to read.

Merged pull requests with titles, descriptions, tickets and flags: [paste]
Flags that are on for customers in this release: [paste]
Last release's notes, as the pattern: [paste]

Give:
1. customer notes: what they can do now, what works differently, what's fixed, each with a link to its change;
2. support notes: how to tell whether a customer has the change, known problems, how to undo it;
3. changes you left out, with the reason (internal, or flag is off);
4. descriptions too vague to use, with a question for the author.

Rules:
- Include only what a customer can see with today's flags.
- Any change to AI answers gets its own line, in plain words.
- No "various improvements." Say what changed or leave it out.
```

### Checklist

- [ ] Written list of what the agent may do alone and what it must ask
- [ ] Automatic rollback uses thresholds people set
- [ ] Every release note links to a change
- [ ] Person edits and publishes the notes
- [ ] Agent explains the risk score, and a rule computes it
- [ ] Agent's pages say what's wrong, what's normal, and the choice to make

## Play 11.15: Give enterprise customers notice of AI behavior changes before the changes reach them.

**When:** before any AI behavior change reaches a customer with a contract or a process built on it

**Who:** release manager, with the account teams

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md)

### Prompt

```text
Write a customer notice about a change in how our AI feature behaves.

What changed: model, prompt, data source or provider: [paste]
Evaluation results before and after, by category: [paste]
Twenty pairs of old and new answers to the same question: [paste]
Contract terms on notice and on companies that process customer data: [paste]

Give:
1. the notice, under 150 words: date, what they'll notice, what could affect their own process, how to preview it, how to turn it off;
2. differences in format from the pairs, such as dates, amounts, length and labels, since these break customers' tools;
3. questions the feature used to answer and now refuses, or the reverse;
4. the last date to send it under the contract terms;
5. whether a new company will process customer data.

Rules:
- Say what got worse as well as what got better.
- Use the words customers see in the product, not model names.
```

### Checklist

- [ ] Notice covers model, prompt, and provider changes
- [ ] Says what could break in the customer's own process
- [ ] Results before and after included, with anything that got worse
- [ ] Sent before the preview opens, within the contract's notice period
- [ ] Legal checked any new provider
- [ ] Off switch named, and it works
