# Decision Rights: TPM, Product, Engineering, and Release

From *The AI-Native Technical Program Manager's Field Manual*, Appendix E.

Use this table to record, for each program and release decision, what an agent does and which named person decides. Agents draft and recommend, and a person decides, except where a rule with a clear threshold acts on its own. Enter the names for your organization, publish the table where agents and people read context, and review it each quarter as agents take on more of the work (Play 3.1). See Chapters 1, 8, and 11.

## Standing Rules

- Agents don't commit another team's date or assign an owner, and they don't mark a sign-off as given until the person has signed in writing (Play 3.1).
- Agents never approve, merge, change branch protection or pipeline secrets, or deploy to production. Set these limits in the code host and pipeline permissions, because an instruction file alone can't stop an agent (Play 3.2).
- Each agent has a named owner who answers for its permissions, instructions, cost, and results (Play 3.6).
- A rule with a clear threshold can act on its own, such as blocking a promotion when a check fails. A call outside the thresholds goes to the person named in the tables (Play 11.14).

## Before the Build

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Spec passes the gate (Play 4.2) | Writes test outlines and lists criteria it couldn't turn into tests | TPM | Spec author, engineering manager | The list of untestable criteria, each with a written decision |
| Intake tier (Play 4.11) | Proposes the tier, quoting the form | [name or role] confirms every top tier and samples the rest | Product | Yes-or-no answers to the tier questions |
| Conflicting requirements (Play 4.5) | Lists conflicting pairs with quotes | The product managers of both PRDs, and their common product leader if they disagree | TPM, engineering managers | The conflict table |
| Prototype gaps required for launch (Play 4.6) | Lists gaps with file paths | [name or role] | Engineering manager, who sizes the required ones | The gap list and sizes |
| Scope change after work starts (Play 4.7) | Drafts the change request | Requester, between the change and a dated alternative | Engineering manager, TPM | The costed change request |
| Dependency date and owner (Play 5.2) | Nothing; it never fills either | Providing team, in writing | Consumer team | The contract fields |
| Dependency running out of slack (Play 5.4) | Checks the triggers each morning and drafts the escalation | Both engineering managers, within one working day, then their common leader | TPM, product owner | Both dates, the slack left, blocked programs, cost of a week's delay |
| Evaluation thresholds for an AI feature (Play 11.9) | Reports scores against the thresholds | Product, legal, and the feature owner, at program start | TPM | Thresholds per request category, including refusals |
| New AI tool, model, or vendor (Play 5.12) | Quotes the vendor terms for each intake question | Security, privacy, legal, and procurement | Requesting team | The intake form with sources |
| Approve an AI program, and when to stop it (Play 4.10) | Checks the sums and lists claims with no source | Sponsor, once finance has checked the numbers | Finance, product, engineering, legal | The business case, with the non-AI option and the stop condition |
| Model and fallback for an AI feature (Play 13.7) | Runs the evaluation set on each candidate and reports cost | Product owner, in writing | Engineering, finance, vendor manager | Results per category, cost per conversation, terms |
| Stop an AI pilot (Play 7.5) | Reports the five exit questions from the data | Quarterly review group, not the project team | Project owner | The same "no" at two reviews in a row |

## Handoff Into Engineering

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Kinds of work that go to agents (EM Field Manual Play 2.11) | Nothing | Engineering manager, per team | TPM | Team's agent results so far |
| Ticket moves to agent-ready (Play 8.1) | Nothing; only people move it | [name or role] | Ticket owner | Criteria, decision records, interface files linked |
| Agent permission list (Play 3.2) | Nothing | [platform or release lead] | Agent owner, security | The written list and the audit log |
| Approve and merge an agent's change (Play 3.2) | Opens, tests, and comments | A code owner who didn't start the agent | Author of the task | Test results and the review |
| New agent version, model, or instruction file (Play 8.11) | Runs the work of the pilot team | [agent platform owner] | Pilot team | Before-and-after measures from the pilot |

## Release

| Decision | What the agent does | Who decides | Consulted | Evidence the decider needs |
|---|---|---|---|---|
| Release tier (Play 11.11) | Nothing; the pipeline computes it | Any person can raise it; only the release team lowers it | Change author | Files, services, and keys the change touches |
| Go/no-go (Play 11.1) | Drafts go, no-go, or go with conditions | Release manager or the tier's named owner | Sign-off owners | The evidence bundle ([Appendix C](../release/launch-readiness-and-go-no-go-scorecard.md)) |
| Gap in results between groups of customers (Play 10.3) | Computes the rate per group, with counts | Feature owner, with legal | Product, support | Rates and counts per group, the cause, and the fix or the reason to accept it |
| Capacity or failure risk accepted at launch (Play 11.4) | Runs the test and reports each result | Release manager, with a name next to each accepted risk | Service owners, vendor manager | Results at twice the peak and for each failed dependency |
| End of the launch watch, and program closure (Play 11.7) | Groups tickets and reports the exit criteria | Run team signs the handover, and the sponsor signs the closure | TPM, support | Exit criteria met, the handover list, and access removed |
| Cost limit per request (Play 11.2) | Measures the candidate | Product owner and finance set it; the pipeline blocks over it | Release manager | The feature's margin |
| Standard change types (Play 11.12) | Records each standard change with its evidence | Change board and auditors | Release manager | Evidence per tier |
| Peak-window rules (Play 11.13) | Nothing | [release manager], with the engineering managers | Product | Reliability and the event calendar |
| Pause or promote a rollout stage (Play 11.14) | Watches the stage, pages, and pauses on set thresholds | Release manager outside the thresholds | Service owners | Metrics against the baseline |
| Roll back during a live degradation (Chapter 12 script) | Automatic rollback on thresholds people set (Play 12.3) | [release manager or incident lead] | Service owners | The trigger and its value |
| Turn an AI feature off (Play 12.9) | Nothing | [named person per feature], without a meeting | Feature owner | The severity level that applies |
| Customer notice of AI behavior change (Play 11.15) | Drafts the notice | [product or release owner]; legal for any new model provider | Account teams | Evaluation results before and after |
| Retire an API version (Play 14.11) | Measures usage and drafts the migration guide | Product owner, in writing | API owner, account teams | Weekly usage per customer |
| Force a client upgrade (Play 15.13) | Nothing | [owner of the written rule] | Product, support | The listed case it matches |

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) points to the sdlc-squad decision table that follows the same rule: the accountable role recommends, and the person running the session ratifies.

*EM Field Manual* is *The AI-Native Engineering Manager's Field Manual*, by the same author ([amazon.com/dp/B0HTYDWN6H](https://www.amazon.com/dp/B0HTYDWN6H)).
