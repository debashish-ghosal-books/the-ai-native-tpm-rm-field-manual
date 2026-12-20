# AI Setups from sdlc-squad, by Play

From *The AI-Native Technical Program Manager's Field Manual*, Appendix N.

Plays with this appendix in their marker line have a ready-made AI setup. Find the play below, load the skill, and read the last column before you act on what comes back.

## About the Kit

The kit is an open source collection of AI roles and skills for software delivery, written by this book's author. Everything in it is plain Markdown, and each skill is a written procedure your AI tool follows. It never connects to your tracker, code host, or wiki. You paste exports in and import what it returns. You don't need it to use this book, since every play's own prompt is in [`plays/`](../plays/).

- **Where:** github.com/deghosal-2026/sdlc-squad, version 0.1.3 (November 2026). Check for the current version before you rely on a path here.
- **Set up once:** download the repository, open the folder in the AI tool you use, and fill in your organization file as `usage/USER-GUIDE.md` describes. Skills read it for facts such as your tracker keys and sprint length.
- **Load a skill:** type `Use the sdlc-squad skill tpm/program-status-review`, with the name from the table, then paste the input it asks for. The files `usage/prompts-<role>.md` hold a sample input for every skill.
- **Redact first:** remove secrets and personal data before you paste. The table in `docs/EXPORTS.md` gives the replacements.
- **What comes back:** every claim names its source, and a fact the skill couldn't find is written `[CONFIRM: ...]`. Each owner is a named person or `[CONFIRM: owner]`. The handoff block at the end lists every open `[CONFIRM]`, the blocking ones first.
- **How far to trust it:** in the November 2026 field test on Claude Haiku, 25 of 30 skills passed on the first pass, and all 30 after five rule fixes. The kit's own limits page says no real team has used version 0.1.3 on its own work yet, and that a model can still ignore its rules. Review every result with `docs/REVIEWING-OUTPUT.md`.

## Setups by Play

| Play | Load | Check, or add yourself |
|---|---|---|
| 2.1 | `tpm/program-status-review` | Every red and yellow row, and five green ones, against the export. The skill was tested on tracker data only, not on pull requests or pipeline runs |
| 2.2 | Same skill, plus `sdm/standup-execution` for blocker ages | Count the rows against the export yourself |
| 2.6 | Schemas in `shared/output-schemas/`, ID rules in `shared/system-conventions.md` | The format check can't tell whether a value is true |
| 2.8 | `sre/write-runbook-and-handoff`, asking for the handoff | Written for on-call shifts. List agent tasks still running as changes in flight |
| 3.1 | `shared/raci.md`, a table of 30 decisions across eight roles | Replace the roles with names from your company |
| 4.2 | `pmt/slice-mvp-and-stories`, then `sde/generate-test-ideas-and-cases` | A criterion with no test case fails the gate |
| 4.3 | `pmt/draft-prd` with the checklist in `docs/REVIEWING-OUTPUT.md`, and `pmt/customer-discovery-and-synthesis` for feedback | Read the quotes behind every theme that changes scope |
| 4.4 | `pmt/draft-prd` | It has no AI section. Paste the thresholds, refusals, response time, and cost as needs |
| 4.6 | `sde/technical-design-and-breakdown`, with the prototype's folder | Redact the code first. It writes a design, and you read the gaps out of it |
| 4.7 | `sdm/scope-cut-and-tradeoffs` | Add evaluation runs and review time to the costs |
| 4.8 | `sde/record-decision`, and `sde/technical-design-and-breakdown` for contract changes | Keep the record in the repository agents read |
| 4.9 | `uxd/design-flows-and-specs` | It covers accessibility. Languages and their evaluation sets are yours |
| 4.11 | `pmt/prioritize-asks` | Answer the AI and data questions before ranking, and recompute a few scores |
| 4.12 | `dat/design-experiment-and-readback` | For live users only, not for offline evaluation of a model |
| 5.2 | `tpm/program-roadmap-and-deps` | It leaves out the interface file and the cost of delay. Add both to the contract |
| 5.7 | Same skill, with each AI vendor entered as a dependency | Tested on teams, not vendors |
| 6.3 | `sdm/sprint-retro` for finished items, then `tpm/program-roadmap-and-deps` for confirmed dates | No skill forecasts. Run your own script |
| 6.4 | `tpm/risk-raid-and-mitigations` | Enter the five signals as early-warning signals |
| 6.6 | Same skill, plus `sec/threat-model-and-security-review` | Paste in the AI failure types, since neither names them |
| 7.4 | `pmt/prioritize-asks`, with the tool list as the requests | Tested on requests, not tools. Check against purchase records |
| 7.6 | `pmt/define-success-metrics`, then `dat/design-experiment-and-readback` | Add cost per request as a guardrail |
| 7.7 | `sdm/operational-health-review`, then `sdm/sprint-planning-and-capacity` | You choose the share to reserve |
| 8.1 | `pmt/slice-mvp-and-stories`, and `sdm/standup-execution` for blockers | A story that names no requirement isn't ready for an agent |
| 8.2 | `sde/design-and-code-reviews`, and `sde/pr-plan-and-rollback-notes` | Tested on people's changes. Approval stays with a person |
| 8.5 | `sde/generate-test-ideas-and-cases` | Compare the agent's tests with its cases |
| 8.7 | `sdm/operational-health-review` | Add reruns by author type from the CI export |
| 8.9 | `sde/deploy-plan-and-release` | Redact scripts and shell history first. It plans the gates and writes no pipeline code |
| 9.4 | Redaction table in `docs/EXPORTS.md` | Do it before anything is pasted. A skill sees text only after the provider does |
| 9.5 | `sec/threat-model-and-security-review` | It maps where outside text enters, and doesn't scan the text |
| 10.1 | `sec/privacy-review`, with logs and transcripts in the input | It doesn't know your provider's retention terms |
| 10.4 | `sec/privacy-review`, and `sec/threat-model-and-security-review` | List the model provider as a place the data goes |
| 10.5 | `sec/privacy-review` | Legal decides which obligations apply |
| 11.1 | `tpm/release-readiness-check` | Add evaluation results and AI cost from the bundle |
| 11.3 | `sec/threat-model-and-security-review` | Add AI attacks from the OWASP lists |
| 11.5 | `sde/generate-test-ideas-and-cases` | It plans the cases and doesn't run them |
| 11.8 | `sre/incident-postmortem` | Add one evaluation case per bad answer |
| 11.12 | `tpm/release-readiness-check` | Use its sections as the starting list. The types are agreed with your board |
| 12.1 | `sde/deploy-plan-and-release` | Enter bad-answer ratings and refusals as guardrails |
| 12.2 | `pmt/customer-discovery-and-synthesis` | Write the evaluation cases yourself |
| 12.3 | `sde/deploy-plan-and-release`, and `sre/define-slos-and-error-budgets` | Add the AI configuration to the rollback steps |
| 12.7 | `sde/pr-plan-and-rollback-notes` | Build the check that blocks drops and renames in the pipeline |
| 12.9 | `sre/incident-postmortem`, with your severity scale | It never assigns a severity on its own |
| 14.1 | `sde/technical-design-and-breakdown` | The specification diff stays in the pipeline |
| 14.6 | `sde/pr-plan-and-rollback-notes`, and `sde/deploy-plan-and-release` | Write one plan per service, and the order between them |
| 16.1 | `roles/tpm.md` as an example, `roles/_TEMPLATE.md` for your own | Have the person whose know-how it is correct the draft |

There's a long version of this table, with what to paste, what each skill returns, and the schema it follows, in [`sdlc-squad-setups-in-full.md`](sdlc-squad-setups-in-full.md).
