# Launch Readiness and Go/No-Go Scorecard by Risk Tier

From *The AI-Native Technical Program Manager's Field Manual*, Appendix C.

Use this scorecard for every release candidate. The pipeline collects the evidence, an agent drafts the recommendation from it, and a named person ratifies the decision. Set the tiers and their required items once with the release team, and store each decision with its bundle for audit (Play 10.2). See Chapter 11.

## Risk Tiers (Play 11.11)

| Tier | What puts a change in it | Approvers | Rollout steps (Play 12.1) |
|---|---|---|---|
| Top | Payment, identity, personal data, or core flows. A new AI feature, a new model, a new source of retrieval data, a new action an AI feature can take. Any edit to its instructions for answers on money, health, or legal rights | The release manager or the tier's named owner, on the evidence bundle | Internal users, an opted-in group, then wider stages, with the full watch time at each |
| Middle | Any other change a customer can see, including other prompt and setting edits inside an AI feature's approved purpose | The code owner or the AI feature's owner, plus a second person for a prompt edit | Internal users, one small external stage, then everyone |
| Lower | Changes customers can't see that a flag or a rollback reverses in minutes, such as a change to an internal tool | One code owner | Straight to everyone, with automatic rollback on |

These tiers are a starting point, and the release team adjusts them to what has failed before. The pipeline computes the tier from what the change touches, such as file paths, services, and configuration keys. A person can raise a tier, but lowering one needs the release team.

## Evidence Bundle (Plays 10.2, 10.3, 10.5, 11.1 to 11.4, 11.6, 11.9, and 11.15)

Any blocking item that's missing or failed means no-go, and a verbal sign-off counts as missing until it's written.

| Item | Required in tiers | Blocking? | Result | Source |
|---|---|---|---|---|
| Tests and verification results | All | Yes | | |
| Evaluation results against the thresholds for each category, including refusals (Play 11.9) | Every AI change | Yes | | |
| Score on 100 recent questions the team hasn't worked on (Play 13.2) | New AI features and new models | Yes | | |
| Security scans | All | Yes | | |
| Flag states, with both states tested | Top, middle | Yes | | |
| Rollback test | Top | Yes | | |
| Error budget remaining | Top, middle | Top only | | |
| Open incidents on the affected services | Top, middle | The approver decides | | |
| Cost per request against the limit and against the current release (Play 11.2) | Every AI change | Yes | | |
| Written sign-offs | Top | Yes | | |
| Capacity test at twice the expected peak against the limits the model provider sets, with each dependency failed on purpose (Play 11.4) | New AI features, and any launch that changes the peak | Yes | | |
| Results per customer group, with counts, and each gap explained (Play 10.3) | AI features that decide or answer about a person | Yes | | |
| Support guide with known failure types and the escalation path (Play 11.6) | New AI features | Yes | | |
| Marketing and sales claims checked against evaluation results (Play 11.6) | New AI features and new claims | Yes | | |
| Legal review of terms and in-product notices for generated content (Play 11.6) | New AI features | Yes | | |
| Customer notice for AI behavior changes, sent before customers get the change (Play 11.15) | Every change the contracts or the notice rule cover | Yes | | |
| Red-team findings, each fixed or formally accepted with an owner (Play 11.3) | New AI features, and new actions for an existing one | Yes | | |
| Evidence of meeting each regulatory obligation, for every market the release goes to (Play 10.5) | Top | Yes | | |
| Standard change type, or change-board review (Play 11.12) | All | Yes | | |

## Recommendation and Decision

- **Agent's recommendation:** GO / NO-GO / GO WITH CONDITIONS
- **Missing or failed items:**
- **Conditions for a go with conditions:**

| Condition | Owner | By when |
|---|---|---|
| | | |

- **Ratified by:** [name, role] · **Decision:** [go, no-go, or go with conditions] · **Date:** [date]
- **Bundle stored at:** [location in the audit store]

## Standard Change Types (Play 11.12)

| Type | Tier | Evidence that counts as approval | Approvals | Rollout steps | Approved by the board on |
|---|---|---|---|---|---|
| | | | | | |

The pipeline records each standard change with its evidence. The board reviews a sample of standard changes each month and every change outside a standard type, such as a first change to a top-tier system. Agent changes use the same types, with a person's approval (Play 3.2).

## First Days After Launch (Play 11.7)

- **Watch period:** [days] · **Launch owner:** [name]
- **Measures and targets:** tickets per 1,000 users or conversations [target] · error rate [target] · adoption against target [target] · share of AI answers rated bad [target]

| Day | Ticket groups (AI-drafted, with counts) | Confirmed by the launch owner | Fixes and owners | Evaluation cases added |
|---|---|---|---|---|
| | | | | |

Write the exit criteria before launch. The watch ends when every criterion hits its target, or on the last allowed end date, when the sponsor decides.

| Exit criterion | Target | Today | Met? |
|---|---|---|---|
| Tickets per 1,000 users or conversations | | | |
| Open severity 1 or 2 problems | 0 | | |
| Cost per request or per conversation, five days running | | | |
| Run team handled an incident or a drill alone | 1 | | |
| Evaluation set has a named keeper | Yes | | |

The run team signs the handover:

- [ ] Runbook, dashboards, on-call rota, and known problems
- [ ] Prompts, AI configuration, and evaluation set, each with a named keeper
- [ ] Model version, retirement date, provider contact, rate limit, and cost limit
- [ ] One full week run by them, with the program team only watching

The sponsor signs the closure:

- [ ] Access removed for the program's people and its agents
- [ ] Temporary environments and contracts ended, and unspent budget returned
- [ ] Benefit check dates given to a named owner (Play 7.6)
- [ ] Lessons turned into checks (Play 11.8), and the audit record complete (Play 10.2)

## Retrospective Close-Out (Play 11.8)

| Finding | Check, gate, or evaluation case that would have caught it | Owner | Date |
|---|---|---|---|
| | | | |

A retrospective closes when each finding has a check, a gate, or for an AI failure, a case in the evaluation set.

## Prompts

- **Recommendation (Play 11.1):** "Here are the evidence bundle and the required items for tier [tier]. For each required item, say whether it's present and passing, failed, or missing, and cite its source. Recommend GO, NO-GO, or GO WITH CONDITIONS. A missing or failed blocking item means NO-GO, and a verbal sign-off counts as missing."
- **Ticket groups (Play 11.7):** "Group these support tickets by cause. For each group, give the count and links to three example tickets. Put any ticket you can't place in a group called 'unclear.'"
- **Release notes (Play 11.14):** "Draft release notes from these merged pull request descriptions, one line for each change a user would notice, each with its link. Don't describe anything that isn't in the descriptions."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for the go/no-go checklist and the postmortem (Plays 11.1, 11.8, and 11.12).
