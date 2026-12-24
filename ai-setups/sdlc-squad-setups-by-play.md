# AI Setups from sdlc-squad, by Play

From *The AI-Native Technical Program Manager's Field Manual*, Appendix N.

Plays with this appendix in their marker line have a ready-made AI setup. Find the play below, load the skill, and read the last column before you act on what comes back.

## About the Kit

The sdlc-squad kit is an open source collection of AI roles and skills for software delivery, written by this book's author. Everything in the kit is plain Markdown, and each skill is a written procedure your AI tool follows. It never connects to your tracker, code host, or wiki. You paste exports in and import what it returns. You don't need it to use this book, since every play's own prompt is in [`plays/`](../plays/).

- **Where:** github.com/deghosal-2026/sdlc-squad, version 0.1.3 (November 2026). Check for the current version before you rely on a path here.
- **Set up once:** download the repository and open its folder in your AI tool. Then complete your organization file as `usage/USER-GUIDE.md` describes, since skills read it for facts such as your tracker keys and sprint length.
- **Load a skill:** type `Use the sdlc-squad skill tpm/program-status-review` with the skill name from the table in its place, and paste the input that skill needs. The files `usage/prompts-<role>.md` hold a sample input for every skill.
- **Redact first:** remove secrets and personal data before you paste. The table in `docs/EXPORTS.md` gives the replacements.
- **What comes back:** every claim cites its source, and the skill writes `[CONFIRM: ...]` for a fact it couldn't find. Each owner is a named person or `[CONFIRM: owner]`. The handoff block at the end lists every open `[CONFIRM]`, the blocking ones first.
- **How far to trust it:** the November 2026 field test on Claude Haiku had 25 of 30 skills pass on the first run, with the other five passing after five rule fixes. The kit's own limits page says no real team has used version 0.1.3 on its own work yet, and that a model can still ignore its rules. Review every result with `docs/REVIEWING-OUTPUT.md`.

## Setups by Play

| Play | Load | Check, or add yourself |
|---|---|---|
| 2.1 | `tpm/program-status-review`. Also the schemas in `shared/output-schemas/` and the ID rules in `shared/system-conventions.md` | Every red and yellow row, and five green ones, against the export. The skill was tested on tracker data only, not on pull requests or pipeline runs. The format check doesn't test whether a value is true |
| 2.2 | Same skill, plus `sdm/standup-execution` for blocker ages | Count the rows against the export yourself |
| 2.6 | `sre/write-runbook-and-handoff`, asking for the handoff | Written for on-call shifts. List agent tasks still running as changes in flight |
| 3.1 | `shared/raci.md`, a table of 30 decisions across eight roles | Replace the roles with names from your company |
| 4.2 | `pmt/slice-mvp-and-stories`, then `sde/generate-test-ideas-and-cases`. Also `pmt/draft-prd` | A criterion with no test case fails the gate. It has no AI section. Paste the thresholds, refusals, response time, and cost as needs |
| 4.3 | `pmt/draft-prd` with the checklist in `docs/REVIEWING-OUTPUT.md`, and `pmt/customer-discovery-and-synthesis` for feedback | Read the quotes behind every theme that changes scope |
| 4.5 | `sde/technical-design-and-breakdown`, with the prototype's folder | Redact the code first. It writes a design, and you read the gaps out of it |
| 4.6 | `sdm/scope-cut-and-tradeoffs` | Add evaluation runs and review time to the costs |
| 4.8 | `pmt/prioritize-asks` | Answer the AI and data questions before ranking, and recompute a few scores |
| 4.9 | `dat/design-experiment-and-readback` | For live users only, not for offline evaluation of a model |
| 5.2 | `tpm/program-roadmap-and-deps` | It leaves out the interface file and the cost of delay. Add both to the contract |
| 5.7 | Same skill, with each AI vendor entered as a dependency | The field test covered team dependencies only, so check the vendor rows yourself |
| 6.3 | `sdm/sprint-retro` for finished items, then `tpm/program-roadmap-and-deps` for confirmed dates | No skill forecasts. Run your own script |
| 6.4 | `tpm/risk-raid-and-mitigations` | Enter the five signals as early-warning signals |
| 6.6 | Same skill, plus `sec/threat-model-and-security-review` | Paste in the AI failure types, since neither names them |
| 7.2 | `pmt/prioritize-asks`, with the tool list as the requests | The field test covered feature requests only. Check the ranking against purchase records |
| 7.4 | `pmt/define-success-metrics`, then `dat/design-experiment-and-readback` | Add cost per request as a guardrail |
| 8.1 | `pmt/slice-mvp-and-stories`, and `sdm/standup-execution` for blockers | A story that doesn't state a requirement isn't ready for an agent |
| 8.2 | `sde/design-and-code-reviews`, and `sde/pr-plan-and-rollback-notes` | The field test used changes written by people. A person still approves |
| 8.4 | `sde/generate-test-ideas-and-cases` | Compare the agent's tests with its cases |
| 8.5 | `sdm/operational-health-review` | Add reruns by author type from the CI export |
| 9.3 | `sec/threat-model-and-security-review` | It maps where outside text enters. Scan that text with your own tools |
| 10.1 | `sec/privacy-review`, with logs and transcripts in the input | It doesn't know your provider's retention terms |
| 10.4 | `sec/privacy-review`, and `sec/threat-model-and-security-review` | List the model provider as a place the data goes |
| 10.5 | `sec/privacy-review` | Legal decides which obligations apply |
| 11.1 | `tpm/release-readiness-check` | Add evaluation results and AI cost from the bundle |
| 11.3 | `sec/threat-model-and-security-review` | Add AI attacks from the OWASP lists |
| 11.5 | `sde/generate-test-ideas-and-cases` | It plans the cases. Running them is your job |
| 11.8 | `sre/incident-postmortem` | Add one evaluation case per bad answer |
| 11.12 | `tpm/release-readiness-check` | Use its sections as the starting list. Agree on the types with your board |
| 12.1 | `sde/deploy-plan-and-release` | Enter bad-answer ratings and refusals as guardrails |
| 12.2 | `pmt/customer-discovery-and-synthesis` | Write the evaluation cases yourself |
| 12.3 | `sde/deploy-plan-and-release`, and `sre/define-slos-and-error-budgets` | Add the AI configuration to the rollback steps |
| 12.5 | `sre/incident-postmortem`, with your severity scale | It never assigns a severity on its own |
| 14.1 | `sde/technical-design-and-breakdown` | The specification diff stays in the pipeline |
| 14.5 | `sde/pr-plan-and-rollback-notes`, and `sde/deploy-plan-and-release` | Write one plan per service, and the order between them |
| 16.1 | `roles/tpm.md` as an example, `roles/_TEMPLATE.md` for your own. Also `sde/deploy-plan-and-release` | Ask the person whose know-how the role file describes to correct the draft. Redact scripts and shell history first. It plans the gates, and your pipeline team writes the code |

There's a long version of this table, with what to paste, what each skill returns, and the schema it follows, in [`sdlc-squad-setups-in-full.md`](sdlc-squad-setups-in-full.md).
