# sdlc-squad Setups in Full, by Play

From *The AI-Native Technical Program Manager's Field Manual*, the long version of Appendix N.

This is the long version of the table in [Appendix N](sdlc-squad-setups-by-play.md) of the book, with what to paste, what each skill returns, and what it leaves out.

Plays that need a working AI setup point here. An entry gives the sdlc-squad skill to use in your AI harness and the input to give it. It also says what comes back and what to check before anyone acts on it.

## About the Kit

The kit is an open source collection of AI roles and skills for software delivery, written by this book's author. Everything in it is plain Markdown, and each skill is a written procedure that the AI harness follows, including one that runs a model on your own machine. The kit never connects to your tracker, code host, or wiki. You paste exports in and import the Markdown it returns.

- **Repository:** github.com/deghosal-2026/sdlc-squad, version 0.1.3 (November 2026). Check the repository for the current version before you rely on a path here.
- **Get the kit:** clone the repository, or download it from GitHub as a ZIP file, and open the folder in the AI harness you use. The repository's user guide, `usage/USER-GUIDE.md`, covers the setup and the ways to run each skill.
- **Your organization file:** fill it in once, as the user guide's section "Your org file, once" describes. Every skill reads it for facts such as your tracker keys, sprint length, and service names.
- **Load a skill:** each Load line below gives the prompt to type, such as `Use the sdlc-squad skill tpm/program-status-review`. The repository's `AGENTS.md` tells the agent what to read, in order: the system conventions, your organization file, the role, the skill, and its output schema. Then give it the input the entry lists. The user guide's prompt books, `usage/prompts-<role>.md`, hold a ready prompt with sample input for every skill.
- **Checks:** every skill ends with a read-back pass that checks its output against the skill's own rules, including the ID prefixes and that each owner is a named person or `[CONFIRM: owner]`. Every skill's handoff block then lists each open `[CONFIRM]` item word for word. The entries below say what else to check yourself.
- **Redact first:** a skill sees your material only after it reaches the AI provider, so remove secrets and personal data before the agent reads anything. The kit's `docs/EXPORTS.md`, section "Redaction," gives the replacements, such as `[REDACTED]` for tokens and keys.

The kit's charter (`WHAT-THIS-IS.md`) sets the rules the skills follow. Each claim cites its source, and the model writes an unknown fact as `[CONFIRM: ...]` instead of guessing it. It labels a design choice missing from the input as `Proposed:`. Each owner is a named person or `[CONFIRM: owner]`, and the person running the session makes every decision.

Each of the 30 skills has a recorded run. In the November 2026 field test on Claude Haiku, 25 of 30 skills passed on the first pass and all 30 after five rule fixes. The kit's own limits page says no real team has used version 0.1.3 on its own work yet. It also says the rules are instructions, which a model can still ignore. Review every artifact before you use it (`docs/REVIEWING-OUTPUT.md`).

## Chapter 1

### Play 2.1: Status rated from tracker exports

- **Load:** `Use the sdlc-squad skill tpm/program-status-review`. Schema: `shared/output-schemas/program-status.md`.
- **Paste:**
  - The review date and cadence.
  - A tracker export of milestones and epics.
  - The goal each item rolls up to.
  - The last report.
  - The risk log's changes since then.
- **Returns:** an Items table and an Asks table. Item rows give the goal, owner, status, evidence with its source, and the change since the last review. An ask lists its owner, a needed-by date, and the cost of not deciding, and the header counts the rows marked `[CONFIRM: evidence]`.
- **Rules it applies:**
  - The rating definitions in Play 2.1.
  - Evidence must predate the review date.
  - A risk with no open mitigation or no mitigation owner gets the red rating.
  - The program's rating can't be better than the rating of its worst item on the critical path.
- **Check:** the skill's read-back pass checks its own format, dates, IDs, and owners, and its handoff block lists every open `[CONFIRM]` item. Neither proves a rating is true, so check every red and yellow row and a sample of green rows against the export.
- **Not in the tested skill:** pull request and pipeline exports as extra evidence. That's this book's suggestion, and the skill's listed inputs are tracker data.

### Play 8.9: Release steps drafted from scripts and history

- **Redact first:** before the agent reads the scripts and the exported shell history, replace tokens, keys, and connection strings with `[REDACTED]` and internal hostnames with `[INTERNAL-URL]`, using the table in the kit's `docs/EXPORTS.md`, section "Redaction." The deploy skill has no redaction step of its own.
- **Plan the gates:** `Use the sdlc-squad skill sde/deploy-plan-and-release`. It returns the ordered gates and a canary ladder with promote criteria and an approver for each step. It also lists rollback triggers for each guardrail metric, with automatic triggers preferred. The skill has no schema file, and its columns are in its output skeleton.
- **Not in the kit:** a skill that writes pipeline code. Use the plan and the scanned history as the input for the pipeline draft, and review that code as in Play 9.3.

### Play 3.1: Decision rights for agents

- **Read:** `shared/raci.md`, a table of 30 decisions across eight roles. Its standing rule matches Play 3.1. The accountable role writes the artifact and recommends, and the person running the session ratifies every decision.
- **Load for go/no-go:** `Use the sdlc-squad skill tpm/release-readiness-check`. It returns a launch checklist and a recommendation of GO, NO-GO, or GO-WITH-CONDITIONS for a person to ratify. A verbal sign-off stays marked `[CONFIRM: verbal → written]` until the person signs in writing.

### Play 4.12: Experiments on live users

- **Load:** `Use the sdlc-squad skill dat/design-experiment-and-readback`. Schema: `shared/output-schemas/experiment.md`.
- **Returns:** a hypothesis with primary and guardrail metrics, and the randomization unit and split. It fixes the stop rules and computes the sample size from your own baseline and traffic, with the formula shown. Run it again with the results pasted in for the read-back.
- **Not covered:** offline evaluation of a model or a prompt. Chapter 13 covers evaluation sets.

### Play 2.6: Shared schemas and IDs

- **Schemas:** `shared/output-schemas/program-roadmap.md`, `raid-log.md`, and `program-status.md`. The readiness checklist has no schema file yet, and its columns are in the skill's output skeleton.
- **IDs:** `shared/system-conventions.md`, section "ID prefixes." One artifact type numbers each kind of ID, and every other artifact quotes it unchanged. The roadmap numbers milestones (`MS-n`) and dependencies (`DEP-n`).
- **Format check:** each skill's read-back pass checks its output against the skill's rules, including the registered ID prefixes and an owner that's a named person, never a team. It can't judge whether a value is true.
- **Unknowns list:** each skill's handoff block lists every `[CONFIRM]` item in the artifact word for word, blocking items first.

## Chapter 4

### Play 4.2: Criteria written as tests

- **Load:** `Use the sdlc-squad skill pmt/slice-mvp-and-stories`. Schema: `shared/output-schemas/jira-epic-and-stories.md`.
- **Returns:** one epic and stories ordered by risk and value, each naming the requirement (`REQ-n`) it serves, with Given/When/Then acceptance criteria and dependencies quoted from the roadmap's `DEP-n`. A line marks where the minimum viable product ends.
- **Then load:** `Use the sdlc-squad skill sde/generate-test-ideas-and-cases`, with the stories pasted. Schema: `shared/output-schemas/test-plan-and-cases.md`. It returns test cases (`TC-n`) traced to the requirements and criteria, and coverage notes that say what isn't tested and why.
- **Check:** a criterion that no test case traces to fails Play 4.2's test-outline check. The test skill lists in its coverage notes each requirement or criterion that no test case covers, with the reason. The slice skill's read-back requires every story to name the requirement it serves.

### Play 4.3: Review of AI-written PRDs

- **Load:** `Use the sdlc-squad skill pmt/draft-prd`. Schema: `shared/output-schemas/confluence-prd-or-rfc.md`.
- **Returns:** a PRD with sourced counts, testable requirements (`REQ-n`), edge cases, non-goals, and open questions. It refers to the roadmap for milestones and never states a date, and a fact missing from the input is written as `[CONFIRM: ...]`.
- **Review:** `docs/REVIEWING-OUTPUT.md` is the checklist. It runs the format check, sorts every `[CONFIRM]`, accepts or rejects every `Proposed:` item, verifies the facts with the most impact, and tags what backs each claim. It also says that an artifact with no `[CONFIRM]` markers and no inputs from the user has invented something.
- **Not in the tested skill:** reviewing a PRD written by another tool. The checklist works on any AI-written PRD, and using it that way is this book's suggestion.

### Play 4.3: Feedback themes with counts and quotes

- **Load:** `Use the sdlc-squad skill pmt/customer-discovery-and-synthesis` (see Play 12.2), with the raw interviews, tickets, or notes pasted with their source and date.
- **Returns:** themes with counts, verbatim quotes, and a label on each theme that says whether it's a signal or an anecdote.
- **Check:** read the quotes behind every theme that will change scope, as Play 4.3 says.

### Play 4.4: AI requirements in the PRD

- **Load:** `Use the sdlc-squad skill pmt/draft-prd`. Schema: `shared/output-schemas/confluence-prd-or-rfc.md`.
- **Returns:** a PRD with testable requirements (`REQ-n`), edge cases (`EC-n`), and open questions. Each non-functional requirement, such as performance, privacy, cost, or compliance, carries its source or `[CONFIRM]`. The skill never sets milestone or release dates, and points to the roadmap's instead.
- **Paste:** the response time, cost per request, evaluation thresholds, and refusals from Play 4.4 as needs in the input. The skill writes one requirement per need, and a need that describes only an exception becomes an edge case.
- **Not in the tested skill:** an AI section. The skill doesn't ask for evaluation thresholds or refusals, so a PRD drafted without them won't flag them as missing. Play 4.4's spec check does.

### Play 4.6: Prototype gap list

- **Redact first:** before the agent reads the prototype's code, replace tokens, keys, connection strings, and internal hostnames, using the table in the kit's `docs/EXPORTS.md`, section "Redaction." The design skill's first step asks you to remove any credentials or internal hostnames it still finds, but by then the code has reached the AI provider (see Play 9.4).
- **Load:** `Use the sdlc-squad skill sde/technical-design-and-breakdown`, with the prototype folder and the PRD as input. Schema: `shared/output-schemas/technical-design-doc.md`.
- **Returns:** a design that cites affected modules by file path and symbol, or marks them `[CONFIRM]`. It lists contract changes, failure modes each with a way to detect it, an ordered rollback, and sub-tasks (`T-n`) traced to the requirements.
- **Use as a gap list:** failure modes with no way to detect them, contracts with no owner, and every `[CONFIRM]` are the prototype's readiness gaps. That reading is this book's. The skill writes a design.

### Play 4.7: Costed change requests

- **Load:** `Use the sdlc-squad skill sdm/scope-cut-and-tradeoffs`. Schema: `shared/output-schemas/decision-record.md`, using its options table.
- **Returns:** ranked options to ship, defer, or cut, each costed on days freed, customer value, technical risk, and the milestones and dependencies (`MS-n`, `DEP-n`) it moves. It ends with a decision for the person running the session.
- **Not in the tested skill:** evaluation runs and review time as costs of a prompt change. Add them to the input yourself.

### Play 4.8: Decision records and contract changes

- **Load:** `Use the sdlc-squad skill sde/record-decision`. Schema: `shared/output-schemas/decision-record.md`. It returns one record with the context and its sources, the choice or "pending: the user decides," the consequences, and each alternative with the reason it wasn't chosen.
- **Load:** `Use the sdlc-squad skill sde/technical-design-and-breakdown` for the contract changes. Its design gives the before and after shape of each data model and API change, and names breaking changes as breaking.
- **Where to keep them:** in the repository the agents read, as Play 4.8 says. The kit returns Markdown and leaves storage to you.

### Play 4.9: Accessibility as observable checks

- **Load:** `Use the sdlc-squad skill uxd/design-flows-and-specs`. Schema: `shared/output-schemas/ux-flow-spec.md`.
- **Returns:** flows (`FL-n`) that start at the user's trigger, a list of screens and states (`ST-n`) that includes loading, empty, and error states, and accessibility requirements (`A11Y-n`) written as checks an observer can run. The skill leaves the choice of accessibility standard to you.
- **Not covered:** localization and evaluation sets per language. Play 4.9 covers those.

### Play 4.11: Ranked intake

- **Load:** `Use the sdlc-squad skill pmt/prioritize-asks`.
- **Returns:** a deduplicated, clustered list of requests ranked on RICE by default or on your own framework, with the basis for each factor shown. Effort comes from engineering or stays `[CONFIRM]`, and a closing list says what wasn't ranked and why.
- **Check:** the skill shows the arithmetic and the basis for every factor, and a factor the input doesn't carry stays `[CONFIRM]`. With no effort supplied, it ranks by reach, impact, and confidence alone and labels the ranking "final rank pending effort." Recompute a few scores from your own numbers.
- **Not in the tested skill:** the intake tiers and the AI and data questions in Play 4.11. Answer them before the ranking.

### Play 6.6: Risk log and threat model

- **Load:** `Use the sdlc-squad skill tpm/risk-raid-and-mitigations`. Schema: `shared/output-schemas/raid-log.md`. It rates each risk by likelihood and impact on fixed scales, with early-warning signals, mitigations, fallbacks, and named owners.
- **Load:** `Use the sdlc-squad skill sec/threat-model-and-security-review`. Schema: `shared/output-schemas/threat-model.md`. It returns the trust boundaries, a STRIDE grid for each boundary, and threats (`TM-n`) mapped to the design's tasks or failure modes. Its sign-off line stays unsigned until a written sign-off is supplied.
- **Not in the tested skills:** AI failure modes such as prompt injection, a model provider outage, or answers that drift. Paste them in from the pre-mortem as candidate risks and threats.

## Chapter 5

### Play 5.2: Dependency contracts

- **Load:** `Use the sdlc-squad skill tpm/program-roadmap-and-deps`. Schema: `shared/output-schemas/program-roadmap.md`.
- **Returns:** a milestones table with each owning team's own dates, and a dependency table (`DEP-n`) with owners, needed-by dates, and slack. It marks the critical path and flags links with zero or unknown slack. The roadmap numbers the `DEP-n` IDs, and every other artifact quotes them unchanged.
- **Not in the tested skill:** the interface file, the check that runs against it, and the cost of a week's delay. Keep the file in the contract registry (Play 5.9) under the same `DEP-n`, and the cost in the contract.

### Play 11.5: End-to-end cases for the dry run

- **Load:** `Use the sdlc-squad skill sde/generate-test-ideas-and-cases` (see Play 8.5), with the acceptance criteria from every team's stories in the launch.
- **Use:** the end-to-end and smoke layer gives the flows for the dry run to script. The coverage notes list what can't run end to end and why, which shows where the dry run needs a real integration instead of a stub. Using the failure-injection layer for the AI provider's rate limits and timeouts is this book's suggestion.
- **Not in the tested skill:** running the tests. The skill plans the cases and doesn't run them or report results, so the agent run and the failure log in Play 11.5 are separate steps.

### Play 5.7: AI vendors in the dependency table

- **Load:** `Use the sdlc-squad skill tpm/program-roadmap-and-deps` (see Play 5.2).
- **Not in the tested skill:** external vendors. The skill was tested on dependencies between teams. Enter each AI vendor as a `DEP-n` with an internal owner, and add the model's retirement date as a program risk with its early-warning signal. That's this book's suggestion.

## Chapter 7

### Play 8.7: Retry loops and flaky tests

- **Load:** `Use the sdlc-squad skill sdm/operational-health-review`.
- **Paste:** the review period, the bug and ticket exports, toil hours, and flaky-test runs with failure counts and blocked merges.
- **Returns:** clusters of recurring bugs, toil, and flaky tests ranked by the capacity each one takes, and remediation tasks (`T-n`) with owners.
- **Not in the tested skill:** agent reruns per merged change by author type. Add the rerun counts from your CI export as flaky-test evidence, which is this book's suggestion.

### Play 7.4: Duplicate AI tools

- **Load:** `Use the sdlc-squad skill pmt/prioritize-asks`, with the list of AI tools, pilots, and initiatives pasted as the requests.
- **Returns:** a deduplicated, clustered list, with what was left out and why.
- **Not in the tested skill:** inventories of tools. The skill was tested on requests, and using it on tools is this book's suggestion. Check each cluster against the purchase and sign-on records.

### Play 7.6: Launch measures and holdout read-back

- **Load:** `Use the sdlc-squad skill pmt/define-success-metrics`. It returns a north-star metric with its denominator, up to three supporting metrics, guardrails with thresholds, the events each metric needs, and a dated decision rule after launch. Baselines and targets come from you or stay `[CONFIRM]`.
- **Load:** `Use the sdlc-squad skill dat/design-experiment-and-readback`, with the holdout results pasted. It reports the rate in each group, the difference, and the guardrails, and makes no claim of significance without the numbers to support it.
- **Not in the tested skills:** cost per request as a guardrail. Add it to the guardrails yourself.

### Play 7.7: Debt capacity and remediation tickets

- **Load:** `Use the sdlc-squad skill sdm/operational-health-review` (see Play 8.7). Its remediation tasks (`T-n`) are written for the next sprint's debt buffer, each with an owner and a definition of done.
- **Load:** `Use the sdlc-squad skill sdm/sprint-planning-and-capacity`. Schema: `shared/output-schemas/sprint-plan-and-capacity.md`. It computes each engineer's net focus days, with every subtraction sourced, and splits the commitment into carry-over, core work, and a debt buffer that never exceeds net focus.
- **Not in the tested skills:** the share of capacity to reserve. The skills plan the buffer you give them, and Play 7.7 sets its size.

## Chapter 2

### Play 2.2: Unknowns, format, and blocker ages

- **Load:** `Use the sdlc-squad skill tpm/program-status-review` (see Play 2.1), with the export of every item in scope.
- **Unknowns:** the skill's handoff block lists every `[CONFIRM]` item word for word, blocking items first, and the report's header counts the rows marked `[CONFIRM: evidence]`. Neither judges the content.
- **Format:** the skill's read-back pass checks its tables, dates, IDs, and owners against its output skeleton.
- **Blockers:** `Use the sdlc-squad skill sdm/standup-execution` (see Play 8.1), with the board and yesterday's blockers pasted. Its blocker log gives each blocker's age, owner, next step, and escalation.
- **Not in the skills:** the row count against the export, which you do, as Play 2.2 says. The status skill is told to give every item in scope a row, and the count shows when the model didn't.

### Play 6.4: Leading signals as early warnings

- **Load:** `Use the sdlc-squad skill tpm/risk-raid-and-mitigations` (see Play 6.6). Each risk gets early-warning signals, a mitigation, a fallback, and a named owner. Each assumption gets the person who verifies it, the method, and a date.
- **Use:** enter the leading signals from Play 6.4 as the early-warning signals of the milestone's risks.

### Play 2.8: Handoffs between sites

- **Load:** `Use the sdlc-squad skill sre/write-runbook-and-handoff`, and ask for the handoff. It returns open incidents, alerts to watch, carried risk, and changes in flight, and marks any unknown command or link `[CONFIRM]`.
- **Not in the tested skill:** a program handoff and agent tasks still running. The skill was written for on-call shifts. Using its handoff for a program, with agent tasks listed as changes in flight, is this book's suggestion.

### Play 6.3: Completion and carry-over by sprint

- **Load:** `Use the sdlc-squad skill sdm/sprint-retro`, with two sprints' done-ticket exports and the two sprint plans.
- **Returns:** completion against commitment, carry-over, and the reopen rate, with each went-well, hurt, or change item citing ticket keys.
- **Use:** it reads two sprints at a time, so run it over the sprints since the team's AI tools and practices last changed, once for each kind of work, as Play 6.3 says.
- **Then load:** `Use the sdlc-squad skill tpm/program-roadmap-and-deps` (see Play 5.2), with each team's confirmed dates. It records the dates each team supplies and computes slack only from them, so a missing date leaves `[CONFIRM: slack]`.
- **Not in the skills:** the forecast. No skill gives you a date. Play 6.3 simulates the remaining work from the items finished in recent weeks, and the team confirms the result.

## Chapter 8

### Play 8.1: Stories that agents may start

- **Load:** `Use the sdlc-squad skill pmt/slice-mvp-and-stories` (see Play 4.2).
- **Requirement check:** the slice skill's read-back requires every story it writes to name the requirement it serves. A ticket that names none is one no agent should pick up.
- **Blockers:** `Use the sdlc-squad skill sdm/standup-execution`, with the board and yesterday's blockers pasted. Its blocker log gives each blocker's age, owner, next step, and escalation. A story with an open blocker isn't ready for an agent.
- **Not in the skills:** a list of the stories whose dependencies are all done. Read it from the board and the blocker log.

### Play 8.2: Pre-review gate and rollback notes

- **Load:** `Use the sdlc-squad skill sde/design-and-code-reviews`. It returns the author's gate before a pull request opens: one concern per change, a self-review, a description a stranger can follow, and both flag states verified. The reviewer's pass lists findings by file and line, each marked blocking or `nit:`, and ends in a verdict. A nit never blocks the merge.
- **Load:** `Use the sdlc-squad skill sde/pr-plan-and-rollback-notes`. Schema: `shared/output-schemas/pr-description.md`. It returns a checklist in merge order, verification commands with their expected output, the migration order, and rollback steps copied from the design, including what a rollback doesn't undo.
- **Not in the tested skills:** changes written by agents. Using the author's gate as the agent's checklist is this book's suggestion, and approval stays with a person (Play 3.2).

### Play 8.5: Tests traced to criteria

- **Load:** `Use the sdlc-squad skill sde/generate-test-ideas-and-cases`. Schema: `shared/output-schemas/test-plan-and-cases.md`.
- **Returns:** test cases across the unit, integration, contract, end-to-end, and failure-injection layers, traced to requirements, acceptance criteria, and the design's failure modes. Coverage notes say what isn't tested and why.
- **Use:** compare the agent's tests with these cases. A criterion with no case is a criterion nobody tested.

## Chapter 11

### Play 11.1: Go/no-go recommendation

- **Load:** `Use the sdlc-squad skill tpm/release-readiness-check`. The skill has no schema file, and its columns are in its output skeleton.
- **Returns:** a checklist of flags (default, ramp, removal date, and both states tested), the migration order, alerts with thresholds, rollback steps copied from the design, smoke tests, support and communications, and named sign-offs with dates. It ends with GO, NO-GO, or GO-WITH-CONDITIONS for a person to ratify, and a verbal sign-off stays `[CONFIRM: verbal → written]`.
- **Not in the tested skill:** evaluation results and AI cost per request. Add them as rows from the pipeline's bundle, which is this book's suggestion.

### Play 11.3: Threat model as the red team's map

- **Load:** `Use the sdlc-squad skill sec/threat-model-and-security-review` (see Play 6.6), with the AI feature's design.
- **Use:** the trust boundaries and the STRIDE grid show where untrusted input enters and what an attacker could reach, which is where the red team starts. Each threat (`TM-n`) maps to a task or failure mode in the design, or becomes a proposal for the design.
- **Not in the tested skill:** AI-specific attacks, such as prompt injection, leaking the system prompt, or harmful output. The skill works through STRIDE and doesn't name them, so add them from the OWASP list as candidate threats, as Play 11.3 says. Residual risk is for a person to accept, and the sign-off line stays unsigned until someone signs in writing.

### Play 11.8: Blameless postmortem

- **Load:** `Use the sdlc-squad skill sre/incident-postmortem`. Schema: `shared/output-schemas/postmortem.md`.
- **Paste:** the logs, chat, and ticket exports for one incident.
- **Returns:** the impact from the counts you supply, a timeline where every entry cites its source, computed durations, contributing factors written as system and process conditions, what was ruled out, and action items (`T-n`) with owners. It names no person as a cause.
- **Not in the tested skill:** turning an AI failure into an evaluation case. Add one action item for each input that produced a bad answer, as Play 11.8 says.

### Play 11.12: Evidence for standard changes

- **Load:** `Use the sdlc-squad skill tpm/release-readiness-check` (see Play 11.1).
- **Use:** its checklist sections (flags, migration order, alerts with thresholds, rollback steps, smoke tests, and sign-offs) give a starting list of the evidence a standard change type should carry. Putting the rows the pipeline can produce for every change into the standard type, and keeping changes that need a person's judgment outside it, is this book's suggestion.
- **Not in the kit:** standard change types, or a record for the change board. The skill recommends GO, NO-GO, or GO-WITH-CONDITIONS for one launch and leaves the decision to a person. Defining the types with the board and the auditors is Play 11.12's work.

## Chapter 12

### Play 12.1: Rollout ladder

- **Load:** `Use the sdlc-squad skill sde/deploy-plan-and-release`. The skill has no schema file.
- **Paste:** your ramp percentages, bake times, and guardrail thresholds, if you have them.
- **Returns:** what ships dark behind a flag, the ordered gates and migrations, and a ladder of audience stages with promote criteria, bake times, and an approver for each step. It also returns a flag ledger with owners and removal dates.
- **Not in the tested skill:** AI output signals such as bad-answer ratings. Enter them as guardrail metrics, which is this book's suggestion.

### Play 12.2: Beta feedback grouped into themes

- **Load:** `Use the sdlc-squad skill pmt/customer-discovery-and-synthesis`, with the partners' reports pasted.
- **Returns:** themes with counts, verbatim quotes, the underlying needs, and a label on each theme that says whether it's a signal or an anecdote. One run produces one artifact.
- **Check:** read the raw reports behind each theme before you act on it, as Play 12.2 says. Each confirmed failure then becomes an evaluation case, which the skill doesn't write.

### Play 12.3: Rollback triggers and SLOs

- **Same skill as Play 12.1:** it writes a rollback trigger for each guardrail metric, tied to a failure mode from the design, and prefers automatic triggers over a person noticing.
- **Load:** `Use the sdlc-squad skill sre/define-slos-and-error-budgets`. Schema: `shared/output-schemas/slo-and-error-budget.md`. It returns indicators as good events over valid events with their queries, and targets from your own choices next to measured results. It adds the error-budget arithmetic, burn-rate alerts, and an error-budget policy.
- **Not in the tested skills:** rolling back AI configuration, and the release record that names the live pair. Add both to the rollback steps (Play 13.1).

### Play 12.7: Migration order and rollback limits

- **Load:** `Use the sdlc-squad skill sde/pr-plan-and-rollback-notes` (see Play 8.2). It writes the migration order with a check for each step, and copies the rollback from the design, including what a rollback doesn't undo. It doesn't write a rollback of its own.
- **Not in the kit:** a check that reads migrations and blocks drops and renames. Build it in the pipeline, as Play 12.7 says.

### Play 12.9: Severity in the postmortem

- **Load:** `Use the sdlc-squad skill sre/incident-postmortem` (see Play 11.8), with your severity scale pasted, including the AI levels from Play 12.9.
- **Returns:** the incident (`INC-n`) with its severity from your scale, or `[CONFIRM: severity]` when you supply none, so the skill never assigns a severity on its own. Nothing enters its timeline without a record behind it, which keeps the time a harmful answer was reported and the time the feature was turned off on the record.
- **Not in the tested skill:** a severity scale. The skill asks for the team's scale and defines no levels, AI or otherwise. Play 12.9 writes them.

## Chapter 14

### Play 14.1: Contract changes named in the design

- **Load:** `Use the sdlc-squad skill sde/technical-design-and-breakdown` (see Play 4.6). Its contract section gives the before and after shape of each schema, endpoint, or event change, with compatibility notes, and names breaking changes as breaking.
- **Not in the kit:** a specification diff in the pipeline. Use a specification diff tool for that check. The design is where a breaking change should first be named.

### Play 14.6: Merge order and deploy order

- **Load:** `Use the sdlc-squad skill sde/pr-plan-and-rollback-notes` (see Play 8.2). Its checklist follows merge order, not the order the work was written.
- **Load:** `Use the sdlc-squad skill sde/deploy-plan-and-release` (see Play 12.1) for the ordered gates, the migrations, and the rollout ladder.
- **Not in the tested skills:** one change split across several services. Write one plan per service and the order between them, which is this book's suggestion.

## Chapter 10

### Play 9.4: Redaction before AI input

- **Redact first:** before any material reaches an AI session, replace real names, email addresses, tokens, keys, connection strings, customer identifiers, and internal hostnames, using the table in the kit's `docs/EXPORTS.md`, section "Redaction." The kit treats this as a find-and-replace you do, because a skill sees the text only after it reaches the AI provider.
- **In the skills:** 18 of the 30 skills start with a redaction step that asks you to remove any personal data, credentials, or internal hostnames still in the input. That catches what you missed, after it was sent.

### Play 9.5: Where untrusted text enters

- **Load:** `Use the sdlc-squad skill sec/threat-model-and-security-review` (see Play 6.6), with the agent's design: what it reads, what it can reach, and what it can write. Its trust boundaries show where outside text enters, and its STRIDE grid covers what an attacker could do from there.
- **Not in the skills:** a check of the text itself for prompt injection. That's why Play 9.5 takes write access and secrets away from any agent that reads outside text.

### Play 10.1: Personal data in AI logs

- **Load:** `Use the sdlc-squad skill sec/privacy-review` (see Play 10.4), and include the prompt logs, response logs, and agent transcripts in the change you describe.
- **Returns:** a section on personal data in logs and telemetry, and a deletion and retention table with a row for every place each `PD-n` is stored or sent. A place the deletion path doesn't reach is listed as a gap.
- **Not invented:** retention is the period you give, or `[CONFIRM: retention]`. The skill doesn't know a provider's retention terms, so check them yourself, as Play 10.1 says.

### Play 10.4: Privacy review and threat model

- **Load:** `Use the sdlc-squad skill sec/privacy-review`. Schema: `shared/output-schemas/privacy-review.md`. It returns an inventory of personal data (`PD-n`) with where it's kept, who can reach it, and how long it's retained. It leaves the lawful basis as `[CONFIRM: legal]`, finds personal data in logs, events, and caches, and gives the deletion path for each place the data goes. Its sign-off line stays unsigned until a written sign-off is supplied.
- **Load:** `Use the sdlc-squad skill sec/threat-model-and-security-review` (see Play 6.6).
- **Not in the tested skills:** the model provider as a place personal data goes, and AI threats such as prompt injection. List the provider as a destination for the data, and add the AI threats to the input. Neither skill claims legal compliance.

### Play 10.5: Regulatory obligations

- **Load:** `Use the sdlc-squad skill sec/privacy-review` (see Play 10.4). It leaves the lawful basis as `[CONFIRM: legal]` and never claims legal compliance.
- **Not in the kit:** a skill that lists the obligations a regulation sets or their dates. Legal decides which obligations apply, as Play 10.5 says.

## Chapter 16

### Play 16.1: Agent instructions from written know-how

- **Example:** `roles/tpm.md` is a role file an AI session loads. It has sections for decision rights, failure modes and corrections, boundaries, and session behavior, which is the shape Play 16.1 asks of an agent instruction file.
- **Template:** `roles/_TEMPLATE.md` has the empty sections for a role file of your own.
