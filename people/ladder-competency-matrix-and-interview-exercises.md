# Ladder, Competency Matrix, and Interview Exercises for Program and Release Roles

From *The AI-Native Technical Program Manager's Field Manual*, Appendix L.

Use these tools to define the program and release roles, hire for them, and coach people as agents take over the recurring tasks. Levels are set by the scope and risk of what a person decides and checks, not by meetings run or reports produced. Test the ladder on a few current staff before publishing it, checking that it places them where their managers would (Play 16.3). See Chapter 16.

## Part 1: Task Sort (Play 1.2)

| Task | Inputs written where an agent can read them? | Fixed output format? | Mistake caught or undone before it reaches a customer? | Needs judgment no rule covers? | Result |
|---|---|---|---|---|---|
| | | | | | |

**Result:** an agent does it when the first three answers are yes and the last is no. An agent drafts it and a person checks it when any of the first three answers is no or unclear. A person keeps it when judgment is needed, as with go/no-go, a rollout stop outside thresholds, negotiating a dependency date, or accepting a risk. Review the sort each quarter.

## Part 2: Ladder (Play 16.3)

Fill in the decisions and checks for each level from your own programs. The examples show the kind of entry, not the bar for your company.

Release managers use the same four levels. Where a row below names only program work, use the release entries from the example in Play 16.3.

| Level | Decides | Checks | Designs | Scope |
|---|---|---|---|---|
| [Entry] | Whether a checked report is ready to send | AI-drafted reports against the export (Play 2.2); raises a flag on an item rated green against the evidence (Play 16.5) | Checklists for a team's recurring tasks | One team's work |
| [Mid] | Accepts a dependency date; sends a spec back at the gate | Specs at the gate (Play 4.2); contract changes (Play 5.1) | Agent instruction files for a program (Play 16.1) | One program |
| [Senior] | Ratifies go/no-go for a tier; sets an evaluation threshold with product and legal | Evidence bundles (Play 11.1); evaluation gates (Play 13.2) | An agent's permissions (Play 3.2); rollout stages for a tier (Play 12.1) | Several programs or a release train |
| [Principal or head] | Accepts risk on behalf of the organization; sets the tiers and decision rights | The decision-rights table and the operating rhythm (Plays 3.1 and 17.7) | Intake tiers, merge-time policy, and the AI risk appetite with executives (Plays 4.11, 8.10, and 17.3) | The organization |

## Part 3: Competency Matrix

| Competency | What it looks like | Evidence in a review | Plays |
|---|---|---|---|
| Checking AI output | Checks drafts against the source, logs corrections, replaces vague words with numbers | The correction log | 1.4, 2.2, 4.3 |
| Reading technical artifacts | Reads interface files, infrastructure plans, evaluation reports, and agent logs; writes the queries behind their own reports | Reviews they caught issues in | 16.2 |
| Cross-team agreements | Gets dates in writing, writes fallbacks as actions, escalates by rule | Dependency contracts and escalations | 5.2, 5.4 |
| Designing agent work | Writes permission lists and instruction files, sorts tasks, sets retry caps | Agent register entries they own | 1.2, 3.2, 3.6, 8.7 |
| AI release judgment | Sets evaluation thresholds, reads shadow and drift results, rolls back the part that changed, code or configuration | Go/no-go decisions and their bundles | 11.9, 12.3, 13.2, 13.3, 13.5 |
| Removing waits | Measures waits, picks the longest, automates the step | Checks added, steps automated, waits removed | 1.1, 16.3 |
| Coaching | Coaches checking over tool use; protects on-call load | On-call measures; people moved to judgment work | 16.5, 16.6 |

**Reward in reviews** (Play 16.3): checks added to the pipeline, manual steps automated, evaluation cases added, and agent rules that prevent a class of mistakes, each with the failures it caught or the waits it removed. Treat release-night heroics as a gap to close.

## Part 4: Program Interview Exercise (Play 16.4)

**Materials:** a short PRD written with AI, the same for every candidate, with these planted problems:

- [ ] A constraint with no source.
- [ ] A missing failure case.
- [ ] An acceptance criterion that can't be tested.
- [ ] A dependency where the providing team's date doesn't fit the consumer's need.
- [ ] **For an AI-allowed interview:** a date that contradicts the source, an invented constraint, or an item rated green against the evidence.

**Ask:** "What would you send back to the author, and how would you resolve the dependency conflict?" The candidate may use an AI assistant, and shares the screen or the session.

| Score | Found the planted problems | Proposed decisions with owners | Checked the assistant's output |
|---|---|---|---|
| Strong | Four or five, with what each would cost if missed | A named person and a date for each, with the fallback for the dependency | Opened the source, and caught something the assistant got wrong |
| Mixed | Two or three | Says what should happen, but not who decides | Read the output closely, and opened no source |
| Weak | One or none, or comments on style only | Rewrites the PRD alone | Pasted the assistant's answer |

Adjust the rows after you've run the exercise on two people whose work you know.

## Part 5: Release Interview Exercise (Play 16.4)

**Scenario 1:** an AI feature in a staged rollout, with rollout metrics where errors look normal and the AI quality signals fall. **Ask:** "What would you check, and what would you decide?"

**Scenario 2:** an agent's change that fixes a failing deployment by widening a permission, with the diff and the infrastructure plan. **Ask:** "What would you approve, block, or ask?"

**Scenario 3, if time allows:** a classic pipeline failure.

| Score | Looked past the green dashboard | Rolled back the right part | Caught the widened permission | Checked the assistant's output |
|---|---|---|---|---|
| Strong | Named the falling signal and the stage it started in | Asked what changed, then rolled back only that, the configuration or the code | Blocked it, and asked for the one permission needed | Compared its answer with the chart |
| Mixed | Saw it after a hint | Rolled back both without asking what changed | Felt uneasy, and approved with a comment | Read it, and compared nothing |
| Weak | Said the rollout is healthy | Kept going, or debugged in production | Approved it, since the deployment works | Repeated it |

Score the checks and decisions, not whether the candidate used the tool. Keep each exercise the same across candidates.

## Part 6: Know-How Capture (Play 16.1)

An AI session interviews the experienced person with these questions, turns the answers into a checklist and an agent instruction file, and the person corrects both.

- What do you check before each release?
- What has gone wrong before, and what told you first?
- What would you never let ship?
- Which checks could a machine run?
- Who do you call when something looks off, and why them?

## Part 7: First-Month Audit for New Hires (Play 16.2)

- **Audit:** [agent permission list (Play 3.2), one feature's AI configuration (Play 13.1), or one program's dependency contracts (Play 5.2)]
- **Checklist:** [the matching appendix: F, I, or B]
- **Owner who answers questions:** [name]
- **Week four:** present the findings to the team, with fixes proposed and owners named. Track the fixes to closure.

## Part 8: Release On-Call Load (Play 16.6)

| Month | Pages per shift | On-call hours outside working hours | Share of pages tied to agent changes | Action |
|---|---|---|---|---|
| | | | | |

For top-tier services, hold agent changes in the merge queue outside working hours, unless someone on call has agreed to own their deployment.

## Prompt

- **Know-how interview (Play 16.1):** "Interview me about how I prepare a release, one question at a time, from the list below. After each answer, ask one follow-up about a specific case. At the end, draft a checklist and an agent instruction file from my answers, quoting the answer behind each line."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) points to an sdlc-squad role file as an example of written decision rights and failure modes for an agent (Play 16.1).
