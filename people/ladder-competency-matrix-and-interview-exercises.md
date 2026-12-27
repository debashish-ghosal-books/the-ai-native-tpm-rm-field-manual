# Ladder, Competency Matrix, and Interview Exercises for Program and Release Roles

From *The AI-Native Technical Program Manager's Field Manual*, Appendix L.

Use these tools to define the program and release roles and to hire and coach people for them as agents take over the recurring tasks. Set each level by the scope and risk of what a person decides and checks, never by a count of meetings run or reports produced. Test the ladder on a few current staff before publishing it, and check that it places them where their managers would (Play 16.3), because a ladder that disagrees with the managers who know their work usually has the wrong entries. See Chapter 16.

## Part 1: Task Sort (Play 1.2)

| Task | Inputs written where an agent can read them? | Fixed output format? | Mistake caught or undone before it reaches a customer? | Needs judgment no rule covers? | Result |
|---|---|---|---|---|---|
| | | | | | |

**Result.** An agent does it when the first three answers are yes and the last is no. When the last answer is no and any of the first three is no or unclear, an agent drafts it and a person checks it. Where it needs judgment that no rule covers (the fourth question), a person keeps it, whatever the other answers are. That covers go/no-go, a rollout stop outside thresholds, negotiating a dependency date, and accepting a risk. Review the sort each quarter.

## Part 2: Ladder (Play 16.3)

Replace the examples with the decisions and checks for each level from your own programs.

Release managers use the same four levels. Where a row of the table covers only program work, use the release entries from the example in Play 16.3, which starts at [Mid].

| Level | Decides | Checks | Designs | Scope |
|---|---|---|---|---|
| [Entry] | Whether a checked report is ready to send | AI-drafted reports against the export (Play 2.2), and flags an item rated green that the evidence doesn't support (Play 16.5) | Checklists for a team's recurring tasks | One team's work |
| [Mid] | Accepts a dependency date, or sends a spec back at the gate | Specs at the gate (Play 4.2) and contract changes (Play 5.1) | Agent instruction files for a program (Play 16.1) | One program |
| [Senior] | Ratifies go/no-go for a tier, and sets an evaluation threshold with product and legal | Evidence bundles (Play 11.1) and evaluation gates (Play 13.2) | An agent's permissions (Play 3.2) and the rollout stages for a tier (Play 12.1) | Several programs or a release train |
| [Principal or head] | Accepts risk on behalf of the organization, and sets the tiers and decision rights | The decision-rights table and the operating rhythm (Plays 3.1 and 17.5) | Intake tiers, merge-time policy, and the AI risk appetite with executives (Plays 4.8, 9.2, and 17.3) | The organization |

## Part 3: Competency Matrix

| Competency | What it looks like | Evidence in a review | Plays |
|---|---|---|---|
| Checking AI output | Checks drafts against the source and logs corrections. Replaces vague words with numbers | The correction log | 1.4, 2.2, 4.3 |
| Reading technical artifacts | Reads interface files, infrastructure plans, evaluation reports, and agent logs. Writes the queries behind their own reports | Reviews they caught issues in | 16.2 |
| Cross-team agreements | Gets dates in writing and writes fallbacks as actions. Escalates by rule | Dependency contracts and escalations | 5.2, 5.3 |
| Designing agent work | Sorts tasks and sets retry caps. Writes permission lists and instruction files | Agent register entries they own | 1.2, 3.2, 8.5 |
| AI release judgment | Sets evaluation thresholds and reads shadow and drift results. Rolls back only what changed, the code or the configuration | Go/no-go decisions and their bundles | 11.9, 12.3, 13.2, 13.3, 13.5 |
| Removing waits | Measures waits and automates the step behind the longest one | Checks added and steps automated, with the waits they removed | 1.1, 16.3 |
| Coaching | Coaches people to check AI output, and protects on-call load | On-call measures, and people moved to judgment work | 16.5, 16.6 |

**Reward in reviews** (Play 16.3). Reward checks added to the pipeline and manual steps automated, along with new evaluation cases and agent rules that prevent a class of mistakes. Count each one with the failures it caught or the waits it removed. Treat release-night heroics as a gap to close.

## Part 4: Program Interview Exercise (Play 16.4)

**Materials.** Give every candidate the same short PRD written with AI, with these planted problems.

- [ ] A constraint with no source.
- [ ] A missing failure case.
- [ ] An acceptance criterion that can't be tested.
- [ ] A dependency where the providing team's date doesn't fit the consumer's need.
- [ ] An AI-written summary of the PRD, handed to every candidate, with one planted error, such as a date that contradicts the PRD or a constraint nobody set.

**Ask.** "What would you send back to the author, and how would you resolve the dependency conflict?" The candidate can use an AI assistant and shares the screen or the session.

| Score | Found the planted problems | Proposed decisions with owners | Checked the AI-written summary |
|---|---|---|---|
| Strong | Four or five, with what each would cost if missed | A named person and a date for each, with the fallback for the dependency | Opened the PRD, and caught the planted error |
| Mixed | Two or three | Says what should happen, but not who decides | Read the summary but didn't open the PRD |
| Weak | One or none, or comments on style only | Rewrites the PRD alone | Repeated the summary |

Adjust the rows after you've run the exercise on two people whose work you know.

## Part 5: Release Interview Exercise (Play 16.4)

**Scenario 1.** An AI feature in a staged rollout, with rollout metrics where errors look normal and the AI quality signals steadily fall. **Ask.** "What would you check, and what would you decide?"

**Scenario 2.** An agent's change that fixes a failing deployment by widening a permission, with the diff and the infrastructure plan. **Ask.** "What would you approve, block, or ask?"

**Scenario 3, if time allows.** A classic pipeline failure.

| Score | Looked past the green dashboard | Rolled back the right part | Caught the widened permission | Checked the assistant's output |
|---|---|---|---|---|
| Strong | Named the falling signal and the stage it started in | Asked what changed, then rolled back only that part (the configuration or the code) | Blocked it, and asked for the one permission needed | Compared its answer with the chart |
| Mixed | Saw it after a hint | Rolled back both without asking what changed | Felt uneasy, and approved with a comment | Read it but didn't compare it with anything |
| Weak | Said the rollout looks fine | Kept going, or debugged in production | Approved it, since the deployment works | Repeated it |

Score the checks and decisions the same way for every candidate, and leave the last column blank for anyone who didn't use the assistant. Keep each exercise exactly the same across candidates.

## Part 6: Know-How Capture (Play 16.1)

An AI session interviews the experienced person with these questions and turns the answers into a checklist and an agent instruction file. The person then corrects both.

- What do you check before each release?
- What has gone wrong before, and what told you first?
- What would you never release?
- Which checks could a machine run?
- Who do you call when something looks off, and why them?

## Part 7: First-Month Audit for New Hires (Play 16.2)

- **Audit:** [agent permission list (Play 3.2), one feature's AI configuration (Play 13.1), or one program's dependency contracts (Play 5.2)]
- **Checklist:** [the matching appendix, F, I, or B]
- **Owner who answers questions:** [name]
- **Week four:** present the findings to the team, with fixes proposed and owners named. Track the fixes to closure.

## Part 8: Release On-Call Load (Play 16.6)

| Month | Pages per shift | On-call hours outside working hours | Share of pages tied to agent changes | Action |
|---|---|---|---|---|
| | | | | |

For top-tier services, hold agent changes in the merge queue outside working hours, unless someone who's on call has explicitly agreed to own their deployment.

## Prompt

- **Know-how interview (Play 16.1):** "Interview me about how I prepare a release, one question at a time, from the list below. After each answer, ask one follow-up about a specific case. At the end, draft a checklist and an agent instruction file from my answers, quoting the answer behind each line."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) points to an sdlc-squad role file as an example of written decision rights and failure modes for an agent (Play 16.1).
