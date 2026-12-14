# Ladder, Competency Matrix, and Interview Exercises for Program and Release Roles

From *The AI-Native Technical Program Manager's Field Manual*, Appendix L.

Use these tools to define the program and release roles, hire for them, and coach people as agents take over the recurring tasks. Levels are set by the scope and risk of what a person decides and checks, not by meetings run or reports produced. Test the ladder on a few current staff before publishing it, checking that it places them where their managers would (Play 13.4). See Chapter 13.

## Part 1: Task Sort (Play 13.1)

| Task | Inputs written where an agent can read them? | Fixed output format? | Mistake caught or undone before it reaches a customer? | Needs judgment no rule covers? | Result |
|---|---|---|---|---|---|
| | | | | | |

**Result:** an agent does it when the first three answers are yes and the last is no. An agent drafts it and a person checks it when any answer is unclear. A person keeps it when judgment is needed, as with go/no-go, a rollout stop outside thresholds, negotiating a dependency date, or accepting a risk. Review the sort each quarter.

## Part 2: Ladder (Play 13.4)

Fill in the decisions and checks for each level from your own programs. The examples show the kind of entry, not the bar for your company.

| Level | Decides | Checks | Designs | Scope |
|---|---|---|---|---|
| [Entry] | Whether a checked report is ready to send | AI-drafted reports against the export (Play 5.1); raises a flag on an item rated green against the evidence (Play 13.12) | Checklists for a team's recurring tasks | One team's work |
| [Mid] | Accepts a dependency date; sends a spec back at the gate | Specs at the gate (Play 2.1); contract changes (Play 3.1) | Agent instruction files for a program (Play 13.2) | One program |
| [Senior] | Ratifies go/no-go for a tier; sets an evaluation threshold with product and legal | Evidence bundles (Play 7.1); evaluation gates (Play 9.3) | An agent's permissions (Play 6.8); rollout stages for a tier (Play 8.1) | Several programs or a release train |
| [Principal or head] | Accepts risk on behalf of the organization; sets the tiers and decision rights | The decision-rights table and the operating rhythm (Plays 1.4 and 14.8) | Intake tiers, merge-time policy, and the AI risk appetite with executives (Plays 2.10, 6.7, and 14.3) | The organization |

## Part 3: Competency Matrix

| Competency | What it looks like | Evidence in a review | Plays |
|---|---|---|---|
| Checking AI output | Checks drafts against the source, logs corrections, replaces vague words with numbers | The correction log | 1.8, 2.2, 5.1 |
| Reading technical artifacts | Reads interface files, infrastructure plans, evaluation reports, and agent logs; writes the queries behind their own reports | Reviews they caught issues in | 13.3 |
| Cross-team agreements | Gets dates in writing, writes fallbacks as actions, escalates by rule | Dependency contracts and escalations | 3.2, 3.4 |
| Designing agent work | Writes permission lists and instruction files, sorts tasks, sets retry caps | Agent register entries they own | 4.1, 6.8, 6.9, 13.1 |
| AI release judgment | Sets evaluation thresholds, reads shadow and drift results, rolls back configuration with code | Go/no-go decisions and their bundles | 8.2, 9.3, 9.5, 9.8, 9.13 |
| Removing waits | Measures waits, picks the longest, automates the step | Checks added, steps automated, waits removed | 1.3, 13.5 |
| Coaching | Coaches checking over tool use; protects on-call load | On-call measures; people moved to judgment work | 13.10 to 13.13 |

**Reward in reviews** (Play 13.5): checks added to the pipeline, manual steps automated, evaluation cases added, and agent rules that prevent a class of mistakes, each with the failures it caught or the waits it removed. Treat release-night heroics as a gap to close.

## Part 4: Program Interview Exercise (Plays 13.6 and 13.8)

**Materials:** a short PRD written with AI, the same for every candidate, with these planted problems:

- [ ] A constraint with no source.
- [ ] A missing failure case.
- [ ] An acceptance criterion that can't be tested.
- [ ] A dependency where the providing team's date doesn't fit the consumer's need.
- [ ] **For an AI-allowed interview:** a date that contradicts the source, an invented constraint, or an item rated green against the evidence.

**Ask:** "What would you send back to the author, and how would you resolve the dependency conflict?" The candidate may use an AI assistant, and shares the screen or the session.

| Score | Found the planted problems | Asked about | Proposed decisions with owners | Checked the assistant's output |
|---|---|---|---|---|
| Strong | | | | |
| Mixed | | | | |
| Weak | | | | |

## Part 5: Release Interview Exercise (Plays 13.7 and 13.8)

**Scenario 1:** an AI feature in a staged rollout, with rollout metrics where errors look normal and the AI quality signals fall. **Ask:** "What would you check, and what would you decide?"

**Scenario 2:** an agent's change that fixes a failing deployment by widening a permission, with the diff and the infrastructure plan. **Ask:** "What would you approve, block, or ask?"

**Scenario 3, if time allows:** a classic pipeline failure.

| Score | Looked past the green dashboard | Rolled back configuration with the code | Caught the widened permission | Checked the assistant's output |
|---|---|---|---|---|
| Strong | | | | |
| Mixed | | | | |
| Weak | | | | |

Score the checks and decisions, not whether the candidate used the tool. Keep each exercise the same across candidates.

## Part 6: Know-How Capture (Play 13.2)

An AI session interviews the experienced person with these questions, turns the answers into a checklist and an agent instruction file, and the person corrects both.

- What do you check before each release?
- What has gone wrong before, and what told you first?
- What would you never let ship?
- Which checks could a machine run?
- Who do you call when something looks off, and why them?

## Part 7: First-Month Audit for New Hires (Play 13.9)

- **Audit:** [agent permission list (Play 6.8), one feature's AI configuration (Play 9.2), or one program's dependency contracts (Play 3.2)]
- **Checklist:** [the matching appendix: F, I, or B]
- **Owner who answers questions:** [name]
- **Week four:** present the findings to the team, with fixes proposed and owners named. Track the fixes to closure.

## Part 8: Release On-Call Load (Play 13.13)

| Month | Pages per shift | On-call hours outside working hours | Share of pages tied to agent changes | Action |
|---|---|---|---|---|
| | | | | |

Limit deployments by agents outside working hours for top-tier services unless someone is on call to own them.

## Prompt

- **Know-how interview (Play 13.2):** "Interview me about how I prepare a release, one question at a time, from the list below. After each answer, ask one follow-up about a specific case. At the end, draft a checklist and an agent instruction file from my answers, quoting the answer behind each line."

Appendix N points to an sdlc-squad role file as an example of written decision rights and failure modes for an agent (Play 13.2).
