# Decision Rights: TPM, Product, Engineering, and Release

From *The AI-Native Technical Program Manager's Field Manual*, Appendix E.

Use this table to record, for each program and release decision, what an agent does and which named person decides. Agents draft and recommend, and only a rule with a clear threshold acts without a person. Fill in the names for your organization, publish the table where agents and people read context, and review it each quarter as agents take on more of the work (Play 1.4). See Chapters 1, 6, and 7.

## Standing Rules

- Agents never commit another team's date, never assign an owner, and never mark a sign-off as given until the person has signed in writing (Play 1.4).
- Agents never approve, merge, change branch protection or pipeline secrets, or deploy to production. The code host and the pipeline enforce this, not the agent's instructions (Play 6.8).
- Every agent has a named owner who answers for its permissions, instructions, cost, and results (Play 6.9).
- A rule with a clear threshold may act on its own, such as blocking a promotion when a check fails. A call outside the thresholds goes to the person named below (Play 7.10).

## Before the Build

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Spec passes the gate (Play 2.1) | Writes test outlines and lists criteria it couldn't turn into tests | TPM | Spec author, engineering manager | The list of untestable criteria, each with a written decision |
| Intake tier (Play 2.10) | Proposes the tier, quoting the form | [name or role] confirms every top tier and samples the rest | Product | Yes-or-no answers to the tier questions |
| Conflicting requirements (Play 2.5) | Lists conflicting pairs with quotes | Product managers and TPM | Engineering managers | The conflict table |
| Prototype gaps required for launch (Play 2.6) | Lists gaps with file paths | [name or role] | Engineering manager, who sizes the required ones | The gap list and sizes |
| Scope change after work starts (Play 2.7) | Drafts the change request | Requester, between the change and a dated alternative | Engineering manager, TPM | The costed change request |
| Dependency date and owner (Play 3.2) | Nothing; it never fills either | Providing team, in writing | Consumer team | The contract fields |
| Blocked dependency (Play 3.4) | Drafts the escalation when the rule trips | The two engineering managers and their common leader | TPM, product owner | Dates, blocked programs, cost of delay |
| Evaluation thresholds for an AI feature (Play 9.13) | Reports scores against the thresholds | Product, legal, and the feature owner, at program start | TPM | Thresholds per request category, including refusals |
| New AI tool, model, or vendor (Play 4.6) | Quotes the vendor terms for each intake question | Security, privacy, legal, and procurement | Requesting team | The intake form with sources |
| Stop an AI pilot (Play 4.9) | Reports the four exit questions from the data | Quarterly review group, not the project team | Project owner | Two reviews in a row failing the same question |

## Handoff Into Engineering

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Kinds of work that go to agents (Field Manual Play 2.1) | Nothing | Engineering manager, per team | TPM | Team's agent results so far |
| Ticket moves to agent-ready (Play 6.1) | Nothing; only people move it | [name or role] | Ticket owner | Criteria, decision records, interface files linked |
| Agent permission list (Play 6.8) | Nothing | [platform or release lead] | Agent owner, security | The written list and the audit log |
| Approve and merge an agent's change (Play 6.8) | Opens, tests, and comments | A code owner who didn't start the agent | Author of the task | Test results and the review |
| New agent version, model, or instruction file (Play 6.10) | Runs the pilot team's work | [agent platform owner] | Pilot team | Before-and-after measures from the pilot |

## Release

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Release tier (Play 7.7) | Nothing; the pipeline computes it | A person may raise it; only the release team lowers it | Change author | Files, services, and keys the change touches |
| Go/no-go (Play 7.1) | Drafts go, no-go, or go with conditions | Release manager or the tier's named owner | Sign-off owners | The evidence bundle (Appendix C) |
| Cost limit per request (Play 7.2) | Measures the candidate | Product owner and finance set it; the pipeline blocks over it | Release manager | The feature's margin |
| Standard change types (Play 7.8) | Records each standard change with its evidence | Change board and auditors | Release manager | Evidence per tier |
| Peak-window rules (Play 7.9) | Nothing | [release manager], with the engineering managers | Product | Reliability and the event calendar |
| Pause or promote a rollout stage (Play 7.10) | Watches the stage, pages, and pauses on set thresholds | Release manager outside the thresholds | Service owners | Metrics against the baseline |
| Roll back during a live degradation (Chapter 8 script) | Automatic rollback on thresholds people set (Play 8.2) | [release manager or incident lead] | Service owners | The trigger and its value |
| Turn an AI feature off (Play 8.9) | Nothing | [named person per feature], without a meeting | Feature owner | The severity level that applies |
| Customer notice of AI behavior change (Play 7.11) | Drafts the notice | [product or release owner]; legal for any new model provider | Account teams | Evaluation results before and after |
| Retire an API version (Play 10.9) | Measures usage and drafts the migration guide | Product owner, in writing | API owner, account teams | Weekly usage per customer |
| Force a client upgrade (Play 11.13) | Nothing | [owner of the written rule] | Product, support | The listed case it matches |

Appendix N points to the sdlc-squad decision table that follows the same rule: the accountable role recommends, and the person running the session ratifies.
