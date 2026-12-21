# Skills

Agent skills for the plays in *The AI-Native Technical Program Manager's Field Manual* that repeat, read several sources, or need code to count. The other plays keep their prompt and checklist in [`plays/`](../plays/). Each folder holds a `SKILL.md` that an AI harness with skills, such as Claude Code, can load: copy the folder into your harness's skills folder (for Claude Code, `.claude/skills/`). The skill does the same job as the play's prompt, with the steps and checks written out. Take out secrets and personal data before you give it anything.

| Skill | Play | What it does |
|---|---|---|
| [`tpm-1-1-wait-map`](tpm-1-1-wait-map/SKILL.md) | 1.1 | Matches tracker items, pull requests and deployments into one dated row per program, so you can see where programs wait |
| [`tpm-2-1-status-from-export`](tpm-2-1-status-from-export/SKILL.md) | 2.1 | Rates every item in a tracker export against written status definitions, with evidence for each rating |
| [`tpm-2-2-status-check`](tpm-2-2-status-check/SKILL.md) | 2.2 | Compares a drafted status report with the tracker export and lists what's missing and what differs |
| [`tpm-2-4-meeting-commitments`](tpm-2-4-meeting-commitments/SKILL.md) | 2.4 | Sorts a meeting transcript into decisions, commitments, suggestions and open questions, and drafts a confirm-or-reject message per person |
| [`tpm-2-8-site-handoff`](tpm-2-8-site-handoff/SKILL.md) | 2.8 | Drafts the end-of-day handoff from one site to the next, including the agent tasks still running and who reviews their output |
| [`tpm-3-4-approver-load`](tpm-3-4-approver-load/SKILL.md) | 3.4 | Works out how much each approver receives against the time a careful review takes, from four weeks of approval exports |
| [`tpm-3-5-decision-expiry-check`](tpm-3-5-decision-expiry-check/SKILL.md) | 3.5 | Compares the recorded basis of each AI decision with what the provider and your own evaluations show today, and flags decisions to renew, change or withdraw |
| [`tpm-3-6-agent-register-review`](tpm-3-6-agent-register-review/SKILL.md) | 3.6 | Compares the agent register with the identities in the code host, tracker and pipeline, and lists unregistered agents, idle agents and agents without an owner |
| [`tpm-4-1-data-readiness-profile`](tpm-4-1-data-readiness-profile/SKILL.md) | 4.1 | Profiles a data export before an AI feature gets a date, and lists the questions for the data's owner |
| [`tpm-4-3-prd-source-check`](tpm-4-3-prd-source-check/SKILL.md) | 4.3 | Compares an AI-written PRD with the inputs it came from, and lists unsourced claims, thin themes and skipped sections |
| [`tpm-4-5-requirement-conflicts`](tpm-4-5-requirement-conflicts/SKILL.md) | 4.5 | Finds requirements in open PRDs that can't all be true |
| [`tpm-4-6-prototype-gap-list`](tpm-4-6-prototype-gap-list/SKILL.md) | 4.6 | Compares an agent-built prototype with the production checklist and lists the readiness gaps, with file paths |
| [`tpm-4-11-intake-tier`](tpm-4-11-intake-tier/SKILL.md) | 4.11 | Proposes an intake tier for a request from its intake form, quoting the answers behind it |
| [`tpm-5-1-interface-change-notice`](tpm-5-1-interface-change-notice/SKILL.md) | 5.1 | Drafts the notice for a breaking interface change from the diff, the registered consumers and a code search |
| [`tpm-5-4-dependency-triggers`](tpm-5-4-dependency-triggers/SKILL.md) | 5.4 | Checks every dependency contract against the escalation triggers each morning and drafts a short message for each one that trips |
| [`tpm-5-5-migration-tracker`](tpm-5-5-migration-tracker/SKILL.md) | 5.5 | Sorts repositories for a platform migration or library upgrade, then tracks each one to merged, blocked or needing a person |
| [`tpm-5-6-vendor-changelog-watch`](tpm-5-6-vendor-changelog-watch/SKILL.md) | 5.6 | Checks partner and vendor API changelogs on a schedule, matches each change to your code, and drafts a ticket per notice |
| [`tpm-5-9-consumer-list`](tpm-5-9-consumer-list/SKILL.md) | 5.9 | Builds the first consumer list for an interface from code search and traffic, for the contract registry |
| [`tpm-5-11-vendor-monthly-review`](tpm-5-11-vendor-monthly-review/SKILL.md) | 5.11 | Measures a vendor's service levels from your own logs and prepares the one-page monthly review |
| [`tpm-5-13-shared-model-map`](tpm-5-13-shared-model-map/SKILL.md) | 5.13 | Groups your model use by provider, version, region and account, and shows which features would fail together and where their fallbacks land |
| [`tpm-6-2-narrowest-gate`](tpm-6-2-narrowest-gate/SKILL.md) | 6.2 | Computes how many changes each delivery step clears per week and where work piles up, from eight weeks of data |
| [`tpm-6-3-forecast-simulation`](tpm-6-3-forecast-simulation/SKILL.md) | 6.3 | Writes and runs a simulation that forecasts a finish week from recent throughput and scope growth |
| [`tpm-6-4-milestone-signals`](tpm-6-4-milestone-signals/SKILL.md) | 6.4 | Checks the leading signals of a slipping milestone each morning and drafts an alert to the owner when one crosses its limit |
| [`tpm-6-5-risk-triggers`](tpm-6-5-risk-triggers/SKILL.md) | 6.5 | Checks the risk log's triggers each morning, moves tripped risks to issues, and once a month looks for missing and vague risks |
| [`tpm-6-9-forecast-scoring`](tpm-6-9-forecast-scoring/SKILL.md) | 6.9 | Logs every forecast as it's made, adds the actual date, and scores each forecasting source on how often the real date landed in its range |
| [`tpm-7-1-model-size-test`](tpm-7-1-model-size-test/SKILL.md) | 7.1 | Runs a recurring AI task on a small and a large model and scores both outputs against approved past outputs, blind |
| [`tpm-7-2-usage-run-rate`](tpm-7-2-usage-run-rate/SKILL.md) | 7.2 | Forecasts this month's AI and cloud usage bill from the recent daily rate and checks it against the alert levels |
| [`tpm-7-4-tools-and-seats`](tpm-7-4-tools-and-seats/SKILL.md) | 7.4 | Finds duplicate AI tools, unused seats and overlapping initiatives from spend, sign-on and intake data |
| [`tpm-8-1-agent-ready-check`](tpm-8-1-agent-ready-check/SKILL.md) | 8.1 | Checks whether a ticket is ready for a coding agent to start |
| [`tpm-8-2-merge-readiness-check`](tpm-8-2-merge-readiness-check/SKILL.md) | 8.2 | Compares an agent's pull request with the team's merge checklist before review |
| [`tpm-8-5-test-trace`](tpm-8-5-test-trace/SKILL.md) | 8.5 | Traces tests to acceptance criteria and finds criteria no test really checks |
| [`tpm-8-12-template-gap-check`](tpm-8-12-template-gap-check/SKILL.md) | 8.12 | Compares a service with the starter template and lists the release defaults it lacks |
| [`tpm-9-1-new-package-check`](tpm-9-1-new-package-check/SKILL.md) | 9.1 | Vets a new package a person or an agent wants to add, from live registry data, including names AI tools invent |
| [`tpm-9-6-ai-component-intake`](tpm-9-6-ai-component-intake/SKILL.md) | 9.6 | Fills in the intake record for an AI SDK or model file from its license and documentation, and lists what's missing |
| [`tpm-9-9-key-access-check`](tpm-9-9-key-access-check/SKILL.md) | 9.9 | Compares who can use signing keys and store accounts with the staff list and last quarter's uses |
| [`tpm-10-2-audit-summary`](tpm-10-2-audit-summary/SKILL.md) | 10.2 | Writes the audit summary for one release from its evidence bundle, with a link to the raw record behind every statement |
| [`tpm-10-3-group-results`](tpm-10-3-group-results/SKILL.md) | 10.3 | Compares an AI feature's results across groups of people, builds paired tests where group data isn't held, and finds patterns in the failures |
| [`tpm-10-5-obligation-watch`](tpm-10-5-obligation-watch/SKILL.md) | 10.5 | Checks the official texts behind an AI feature's obligations each quarter and drafts questions and milestone updates for legal |
| [`tpm-10-6-release-replay`](tpm-10-6-release-replay/SKILL.md) | 10.6 | Answers the ten audit questions about a past release from the audit store, with the exact record behind each answer |
| [`tpm-11-2-cost-per-request-check`](tpm-11-2-cost-per-request-check/SKILL.md) | 11.2 | Runs the live version and the candidate of an AI feature on the same fixed requests and compares cost per request against the limit |
| [`tpm-11-6-claims-check`](tpm-11-6-claims-check/SKILL.md) | 11.6 | Checks every claim about an AI feature in launch copy, sales decks and in-product text against its evaluation results |
| [`tpm-11-7-launch-ticket-triage`](tpm-11-7-launch-ticket-triage/SKILL.md) | 11.7 | Groups each day's launch support tickets by cause, compares with earlier days, and pulls out harm and wrong AI answers |
| [`tpm-11-14-release-notes`](tpm-11-14-release-notes/SKILL.md) | 11.14 | Drafts customer and support release notes from the merged changes and the flags that are on |
| [`tpm-12-1-stage-check`](tpm-12-1-stage-check/SKILL.md) | 12.1 | Compares a rollout stage with the live version on errors and AI quality signals, and recommends move on, stay or stop |
| [`tpm-12-4-flag-cleanup`](tpm-12-4-flag-cleanup/SKILL.md) | 12.4 | Reports flags past their removal date each week and prepares the removal change for the oldest one |
| [`tpm-12-5-shadow-diff`](tpm-12-5-shadow-diff/SKILL.md) | 12.5 | Groups the differences between an old service and its AI-written rewrite on shadow traffic, and flags wrong results first |
| [`tpm-12-8-failure-rate-by-kind`](tpm-12-8-failure-rate-by-kind/SKILL.md) | 12.8 | Computes change failure rate and recovery time by author type and kind of change over 13 weeks, and says which differences the counts support |
| [`tpm-13-2-evaluation-gate`](tpm-13-2-evaluation-gate/SKILL.md) | 13.2 | Runs the evaluation set on a candidate prompt, model or retrieval change and the live version, compares case by case, and returns PASS or BLOCK |
| [`tpm-13-4-model-retirement-watch`](tpm-13-4-model-retirement-watch/SKILL.md) | 13.4 | Checks configuration for unpinned model names, watches providers for retirement notices, and plans the move backward from the end date |
| [`tpm-13-5-drift-watch`](tpm-13-5-drift-watch/SKILL.md) | 13.5 | Samples live answers daily, scores them with the evaluation rubric, tracks seven-day averages, and investigates drift with no release behind it |
| [`tpm-14-3-tool-definition-test`](tpm-14-3-tool-definition-test/SKILL.md) | 14.3 | Tests changed tool definitions by running customer-style tasks through common agent frameworks against the current and the proposed definitions |
| [`tpm-14-11-deprecation-tracker`](tpm-14-11-deprecation-tracker/SKILL.md) | 14.11 | Tracks a retiring API version's usage per customer each week, drafts outreach for the largest users, and reports against the retirement date |
| [`tpm-14-12-change-suspects`](tpm-14-12-change-suspects/SKILL.md) | 14.12 | Ranks the deploys, flag changes and AI configuration releases that could explain an incident, from the change events before it |
| [`tpm-15-2-crash-groups`](tpm-15-2-crash-groups/SKILL.md) | 15.2 | Groups crash reports from a staged store rollout by cause, links new groups to likely changes, and compares the new version with the old |
| [`tpm-15-4-store-ai-rules-check`](tpm-15-4-store-ai-rules-check/SKILL.md) | 15.4 | Checks a release's AI features, privacy answers and listing text against each store's current AI rules before submission |
| [`tpm-15-10-managed-device-plan`](tpm-15-10-managed-device-plan/SKILL.md) | 15.10 | Works out when each release really reaches devices that IT teams, stores or platform owners control, and what to ask each group |
| [`tpm-16-1-know-how-interview`](tpm-16-1-know-how-interview/SKILL.md) | 16.1 | Interviews an experienced release or program person, one question at a time, and turns the answers into checklist items, agent rules and pipeline checks |
| [`tpm-16-6-on-call-load`](tpm-16-6-on-call-load/SKILL.md) | 16.6 | Reviews three months of pages for on-call load, noisy alerts and pages tied to agent changes |
