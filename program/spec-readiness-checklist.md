# Spec Readiness Checklist

From *The AI-Native Technical Program Manager's Field Manual*, Appendix A.

Use this checklist at the spec gate, before a request enters the build. The spec author fills it in, the TPM checks it, and AI sessions do the reading and matching while people make each decision. Put the checklist in the intake template and the AI feature section in the PRD template. See Chapter 4.

## Intake Tier (Play 4.8)

Answer each question yes or no. An AI session can propose the answers from the intake form and quote the form for each one. A person confirms every top-tier assignment.

- [ ] Does the change involve more than one team, or need a dependency contract?
- [ ] Does it add an AI feature, give an existing one a new job or new users, add a model vendor, or send new customer data to a model?
- [ ] Does it touch payment, identity, or personal data?

Any yes on the AI or data questions puts the request in the top tier. A yes on the team question alone makes it a cross-team program. No to all three makes it a single-team change on the short path. A prompt edit inside the feature's approved purpose is a single-team change, and it goes out with its evaluation run (Play 13.2). This tier sets the planning. The release tier in [Appendix C](../release/launch-readiness-and-go-no-go-scorecard.md) sets the evidence each change needs before release. **Tier:** [tier] · **Confirmed by:** [name] · **Date:** [date]

## Business Case (Play 4.7)

Fill this in before an AI program gets people or budget, on one page.

**Problem:** [for whom, how often, and what it costs a month now]

| Option | Build cost | Running cost a month, with the people who review answers | Expected result, as a range | Net benefit a month |
|---|---|---|---|---|
| Do nothing | | | | |
| Best option without AI | | | | |
| AI option | | | | |

- **Payback time finance allows:** [months]
- **Break-even:** the success rate at which the AI option pays back its extra build cost in that time, compared with the option without AI: [rate]
- **Stop condition,** at or above the break-even**:** [result, measured how, by what date]
- **Decided by:** [name] · **Decision date:** [date]
- **Runs as:** [fixed plan for these parts, short experiments for those]
- **Benefit owner after launch** (Play 7.4)**:** [name]

**Approved by the sponsor and finance:** [names, date]

## Spec Gate (Plays 4.1 to 4.6)

- [ ] **Data ready.** For every source the feature reads or is tested on, the data owner, the engineering lead, and privacy answered the six questions in the table below. Every source the launch needs has a go. Each no-go is a dated item on the dependency table, or out of the launch (Play 4.1).
- [ ] **Criteria as tests.** Each acceptance criterion states a starting state, an action, and a result someone can observe, in Given/When/Then form. The list of criteria the AI session couldn't turn into a test is empty, or each item has a written decision (Play 4.2).
- [ ] **Unhappy paths.** Each user action has a criterion for its failure case, such as an empty input, a timeout, or a denied permission (Play 4.2).
- [ ] **Sources.** Every number, constraint, and named requirement traces to an attached input. Each statement the second AI session found without a source has a source now, or a person decided it (Play 4.3).
- [ ] **Sections models skip.** The PRD covers failure behavior, privacy and retention, accessibility, cost per request, and what happens when the model refuses or gives a wrong answer (Play 4.3).
- [ ] **Feedback themes.** Each theme that shapes scope has a count and verbatim quotes with links to sources. The spec labels a theme that rests on one source as an anecdote (Play 4.3).
- [ ] **AI feature section.** Each AI feature has all five entries in the table below, and a missing entry fails the gate (Play 4.2).
- [ ] **Conflicts.** This week's conflict check included the PRDs that touch the same services, data, or screens. A person decided each conflict it found and wrote the decision into both PRDs (Play 4.4).
- [ ] **Prototype.** A prototype came in with the question it answers and a readiness gap list. An AI prototype also has evaluation results on data that looks like production, or a plan to get them (Play 4.5).
- [ ] **Shared decisions and data.** Each shared technical choice has a written decision, and each shared dataset has a named owner and format. The files the teams' agents load as context link to both.
- [ ] **Accessibility, localization, and platforms.** Accessibility requirements are observable checks, user-facing strings go through the translation system, each supported language has an evaluation set, and the spec states which platforms get which features at launch.
- [ ] **Top tier only.** The team has held the pre-mortem, and each remaining risk has an early-warning signal, a mitigation, a fallback, and a named owner. A feature that reads untrusted input has a threat model (Play 6.6).

## Data Check (Play 4.1)

| Question, for each source | What the team found | Go, no-go, or fix |
|---|---|---|
| Who owns it, and who updates it? | | |
| May we use it for this purpose? | | |
| How complete is it? Read 200 real records with the owner | | |
| How old is it when the feature reads it? | | |
| Does it cover the people the feature will serve? | | |
| Who writes and scores the test cases, and how many hours? | | |

Ask the questions again when the feature gets a new use or a new group of customers.

## AI Feature Section (Play 4.2)

| Entry | Requirement | Source or decision |
|---|---|---|
| Response time at [percentile] | | |
| Cost per request or per conversation (say which), from the feature's margin (Play 11.2) | | |
| Evaluation thresholds, by category (Play 11.9) | | |
| Requests to refuse, with the expected response | | |
| Cases handed to a person | | |

Review these entries at every later change to the model or the prompt.

## Prompts for the AI Checks

Give each prompt its inputs with their IDs, and keep the output with the spec.

- **Test outline (Play 4.2):** "For each acceptance criterion below, write a test outline. Then list every criterion you couldn't turn into a test, with the reason. Don't add or rewrite criteria."
- **Unsourced statements (Play 4.3):** "Here are a PRD and the inputs it was drafted from. Quote every statement in the PRD that has no source in the inputs, with its section. Don't judge whether the statement is right."
- **Conflicts (Play 4.4):** "Here are the requirements from these PRDs, each with its ID. List every pair that can't both be true, with the two IDs, the kind of conflict, and a quote from each. Don't resolve any conflict."
- **Prototype gaps (Play 4.5):** "Compare this code with the production checklist below. For each gap, cite the file path and say what's missing. Don't mark an item as met unless you can point to the code that meets it."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for these plays, except the conflict check.

## Readiness Gap List (Play 4.5)

| Gap | File path | Required for launch or deferrable | Size (engineering manager) | Owner |
|---|---|---|---|---|
| | | | | |

## Change Request (Play 4.6)

Use it for every change asked for after work starts, including a prompt edit.

- **What changes:**
- **Acceptance criteria and evaluation sets it touches:**
- **Work it adds** (review, evaluation runs, tests, documentation)**:**
- **Milestone or dependency that moves:**
- **Size** (engineering manager)**:**
- **Requester's choice:** this release, or [dated alternative]
- **Decided by:** [name] · **Date:** [date]

A prompt or model change always includes a full evaluation run in its cost (Play 13.2).

## Sign-Off

| Role | Name | Date |
|---|---|---|
| Spec author | | |
| TPM | | |
| Engineering manager | | |
