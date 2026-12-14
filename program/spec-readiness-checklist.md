# Spec Readiness Checklist

From *The AI-Native Technical Program Manager's Field Manual*, Appendix A.

Use this checklist at the spec gate, before a request enters the build. The spec author fills it in, the TPM checks it, and AI sessions do the reading and matching while people make each decision. Put the checklist in the intake template and the AI feature section in the PRD template. See Chapter 2.

## Intake Tier (Play 2.10)

Answer each question yes or no. An AI session can propose the answers from the intake form, quoting the form for each one, and a person confirms every top-tier assignment.

- [ ] Does the change cross team lines or need a dependency contract?
- [ ] Does it change how an AI feature behaves, add a model vendor, or send customer data to a model?
- [ ] Does it touch payment, identity, or personal data?

Any yes on the AI or data questions puts the request in the top tier. **Tier:** [tier] · **Confirmed by:** [name] · **Date:** [date]

## Spec Gate (Plays 2.1 to 2.9)

- [ ] **Criteria as tests.** Every acceptance criterion names a starting state, an action, and a result someone can observe, in Given/When/Then form. The list of criteria the AI session couldn't turn into a test is empty, or each item has a written decision (Play 2.1).
- [ ] **Unhappy paths.** Every user action has a criterion for its failure case, such as an empty input, a timeout, or a denied permission (Play 2.1).
- [ ] **Sources.** Every number, constraint, and named requirement traces to an attached input. Each statement the second AI session found without a source has a source now, or a person decided it (Play 2.2).
- [ ] **Sections models skip.** The PRD covers failure behavior, privacy and retention, accessibility, cost per request, and what happens when the model refuses or gives a wrong answer (Play 2.2).
- [ ] **Feedback themes.** Each theme that shapes scope has a count and verbatim quotes with links to sources. A theme that rests on one source is marked as an anecdote (Play 2.3).
- [ ] **AI feature section.** Every AI feature has all five entries in the table below, and a missing entry fails the gate (Play 2.4).
- [ ] **Conflicts.** This week's conflict check covered every PRD that touches the same services, data, or screens, and a person decided each conflict it found, with the decision written into both PRDs (Play 2.5).
- [ ] **Prototype.** A prototype came in with the question it answers and a readiness gap list. An AI prototype also has evaluation results on data that looks like production, or a plan to get them (Play 2.6).
- [ ] **Shared decisions and data.** Each shared technical choice has a decision record, and each shared dataset has a data contract. Both are linked from the files the teams' agents load as context (Play 2.8).
- [ ] **Accessibility, localization, and platforms.** Accessibility requirements are observable checks, user-facing strings go through the translation system, each supported language has an evaluation set, and the parity table is attached (Play 2.9).
- [ ] **Top tier only.** The pre-mortem is done, and each remaining risk has an early-warning signal, a mitigation, a fallback, and a named owner. A feature that reads untrusted input has a threat model (Play 2.11).

## AI Feature Section (Play 2.4)

| Entry | Requirement | Source or decision |
|---|---|---|
| Response time at [percentile] | | |
| Cost per request, from the feature's margin (Play 7.2) | | |
| Evaluation thresholds, by category (Play 9.13) | | |
| Requests to refuse, with the expected response | | |
| Cases handed to a person | | |

Review these entries at every later change to the model or the prompt.

## Prompts for the AI Checks

Give each prompt its inputs with their IDs, and keep the output with the spec.

- **Test outline (Play 2.1):** "For each acceptance criterion below, write a test outline. Then list every criterion you couldn't turn into a test, with the reason. Don't add or rewrite criteria."
- **Unsourced statements (Play 2.2):** "Here are a PRD and the inputs it was drafted from. Quote every statement in the PRD that has no source in the inputs, with its section. Don't judge whether the statement is right."
- **Conflicts (Play 2.5):** "Here are the requirements from these PRDs, each with its ID. List every pair that can't both be true, with the two IDs, the kind of conflict, and a quote from each. Don't resolve any conflict."
- **Prototype gaps (Play 2.6):** "Compare this code with the production checklist below. For each gap, cite the file path and say what's missing. Don't mark an item as met unless you can point to the code that meets it."

Appendix N gives the sdlc-squad skills for these plays, except the conflict check.

## Readiness Gap List (Play 2.6)

| Gap | File path | Required for launch or deferrable | Size (engineering manager) | Owner |
|---|---|---|---|---|
| | | | | |

## Change Request (Play 2.7)

Use it for every change asked for after work starts, including a prompt edit.

- **What changes:**
- **Acceptance criteria and evaluation sets it touches:**
- **Work it adds** (review, evaluation runs, tests, documentation)**:**
- **Milestone or dependency that moves:**
- **Size** (engineering manager)**:**
- **Requester's choice:** this release, or [dated alternative]
- **Decided by:** [name] · **Date:** [date]

A prompt or model change always includes a full evaluation run in its cost (Play 9.3).

## Sign-Off

| Role | Name | Date |
|---|---|---|
| Spec author | | |
| TPM | | |
| Engineering manager | | |
