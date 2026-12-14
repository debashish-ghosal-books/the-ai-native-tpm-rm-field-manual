# Launch Readiness and Go/No-Go Scorecard by Risk Tier

From *The AI-Native Technical Program Manager's Field Manual*, Appendix C.

Use this scorecard for every release candidate. The pipeline collects the evidence, an agent drafts the recommendation from it, and a named person ratifies the decision. Set the tiers and their required items once with the release team, and store each decision with its bundle for audit (Play 12.9). See Chapter 7.

## Risk Tiers (Play 7.7)

| Tier | What puts a change in it | Approvers | Rollout steps (Play 8.1) |
|---|---|---|---|
| Top | Payment, identity, personal data, core flows, and any change to an AI feature customers use, including its prompts, model, or retrieval data | | |
| [Middle] | [reach and reversibility] | | |
| [Lower] | [reach and reversibility] | | |

The pipeline computes the tier from what the change touches, such as file paths, services, and configuration keys. A person may raise a tier, and only the release team may lower one.

## Evidence Bundle (Plays 7.1, 7.2, 7.3, 7.11, and 9.13)

Mark the tiers that require each item. Any blocking item that's missing or failed means no-go, and a verbal sign-off counts as missing until it's written.

| Item | Required in tiers | Blocking? | Result | Source |
|---|---|---|---|---|
| Tests and verification results | | | | |
| Evaluation results against the thresholds for each category, including refusals (Play 9.13) | | | | |
| Security scans | | | | |
| Flag states, with both states tested | | | | |
| Rollback test | | | | |
| Error budget remaining | | | | |
| Open incidents on the affected services | | | | |
| Cost per request against the limit and against the current release (Play 7.2) | | | | |
| Written sign-offs | | | | |
| Support guide with known failure types and the escalation path (Play 7.3) | | | | |
| Marketing and sales claims checked against evaluation results (Play 7.3) | | | | |
| Legal review of terms and in-product notices for generated content (Play 7.3) | | | | |
| Customer notice for AI behavior changes, sent before the change reaches them (Play 7.11) | | | | |
| Standard change type, or change-board review (Play 7.8) | | | | |

## Recommendation and Decision

- **Agent's recommendation:** GO / NO-GO / GO WITH CONDITIONS
- **Missing or failed items:**
- **Conditions,** for a go with conditions:

| Condition | Owner | By when |
|---|---|---|
| | | |

- **Ratified by:** [name, role] · **Decision:** [go, no-go, or go with conditions] · **Date:** [date]
- **Bundle stored at:** [location in the audit store]

## Standard Change Types (Play 7.8)

| Type | Tier | Evidence that counts as approval | Approvals | Rollout steps | Approved by the board on |
|---|---|---|---|---|---|
| | | | | | |

The pipeline records each standard change with its evidence. The board reviews a sample of standard changes each month and every change outside a standard type, such as a first change to a top-tier system. Agent changes use the same types, with a person's approval (Play 6.8).

## First Days After Launch (Play 7.5)

- **Watch period:** [days] · **Launch owner:** [name]
- **Measures and targets:** tickets per thousand users [target] · error rate [target] · adoption against target [target] · share of AI answers rated bad [target]

| Day | Ticket groups (AI-drafted, with counts) | Confirmed by the launch owner | Fixes and owners | Evaluation cases added |
|---|---|---|---|---|
| | | | | |

Close the watch with a short report to the steering meeting.

## Retrospective Close-Out (Play 7.4)

| Finding | Check, gate, or evaluation case that would have caught it | Owner | Date |
|---|---|---|---|
| | | | |

A retrospective closes when each finding has a check, a gate, or for an AI failure, a case in the evaluation set.

## Prompts

- **Recommendation (Play 7.1):** "Here are the evidence bundle and the required items for tier [tier]. For each required item, say whether it's present and passing, failed, or missing, and cite its source. Recommend GO, NO-GO, or GO WITH CONDITIONS. A missing or failed blocking item means NO-GO, and a verbal sign-off counts as missing."
- **Ticket groups (Play 7.5):** "Group these support tickets by cause. For each group, give the count and links to three example tickets. Put any ticket you can't place in a group called 'unclear.'"
- **Release notes (Play 7.10):** "Draft release notes from these merged pull request descriptions, one line for each change a user would notice, each with its link. Don't describe anything that isn't in the descriptions."

Appendix N gives the sdlc-squad skills for the go/no-go checklist and the postmortem (Plays 7.1, 7.4, and 7.8).
