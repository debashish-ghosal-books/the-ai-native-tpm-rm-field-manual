# Steering Committee and Weekly Brief Templates

From *The AI-Native Technical Program Manager's Field Manual*, Appendix K.

Use these templates for the weekly brief, the steering meeting, the handoff between sites, the war room, the executive readout, and the board report. An AI session drafts each one from the exports, and a person checks it against the source before it goes out. Every number comes from a tracker query or a spreadsheet, and the model writes only the commentary. See Chapters 2 and 17.

## Part 1: Weekly Brief (Plays 2.1 and 2.2)

**Program:** [name] · **Week ending:** [date] · **Owner:** [name] · **Checked by:** [name] · **Rating:** [no greener than the reddest item on the critical path]

**1. Oldest blockers** (from the board, placed before anything the model wrote, ten as a starting point)

| Blocker | Age in days | Owner | Next step | Escalation |
|---|---|---|---|---|
| | | | | |

**2. Asks for the steering meeting**

| Ask | Owner | Needed by | Cost of not deciding |
|---|---|---|---|
| | | | |

**Rating definitions.** Give these to the session before the data. Green is no days late against the baseline and free of open risks. Yellow is a named risk with an open mitigation and a named mitigation owner. Red is a missed milestone or no credible path. A risk without an open mitigation or a mitigation owner counts as red, and so does a late item with no risk logged.

**3. Every item in scope**

| ID | Type: milestone, epic, dependency, or risk | Rating | Evidence (ticket, pull request, or run, dated before the review) | Change since last week |
|---|---|---|---|---|
| | | | | |

**4. Leading signals** (Play 6.4)

| Signal | Alert at (starting points) | Today | Owner's reply: expected, watching, or a risk |
|---|---|---|---|
| Scope growth | 10% over the baseline | | |
| Review queue age | Twice its eight-week median | | |
| Rework within 14 days | Twice its eight-week share | | |
| Float used on critical and near-critical work | Any loss of three days or more | | |
| Evaluation trend for AI work | Two weeks in a row below the pass mark | | |

**5. Open unknowns:** every `[CONFIRM]` item, verbatim, blocking first.

## Part 2: Check Before Sending (Play 2.2)

- [ ] Every item in the export has a row, counted by type against the export, and someone looked up any missing ID.
- [ ] A reviewer checked all red and yellow items, the critical path, and five random green items against their source.
- [ ] The brief gives the number behind words such as "minor," "slight," or "on track."
- [ ] The data shows every change the brief claims since last week.
- [ ] Every correction is in the correction log.

**Correction log** (Plays 1.4 and 2.2)

| Date | Claim | Source that contradicted it | Reviewer |
|---|---|---|---|
| | | | |

When corrections rise suddenly, check first whether the data or the prompt changed, and then whether the model version did.

## Part 3: Steering Meeting (Play 2.1)

- **Sent:** the checked brief, a day ahead.
- **Length:** [thirty minutes as a starting point]. Cancel the meeting when there are no asks.
- **Agenda:** the asks, in order. Take each to a decision or a named next step.
- **Status questions:** in writing, to the brief's owner.

| Ask | Decision or next step | Owner | Date | Recorded in the brief |
|---|---|---|---|---|
| | | | | |

## Part 4: Dates as Ranges (Play 6.3)

Use only the weeks since the team's AI tools and practices last changed, at least six of them.

| Item | Kind of work | Items left | New items a week | Items finished in each recent week | Half of the runs finish by | 85% of the runs finish by | Confirmed by the team |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Both dates come from 10,000 simulated runs of a script you keep and run yourself (Play 6.3). Teams get the first date, and customers and sales get the second. An AI feature commits to its evaluation gate date, and the launch date follows after it passes (Play 11.9).

## Part 5: Handoff Between Sites (Play 2.6)

**From:** [site, person] · **To:** [site, person] · **Date:** [date]

- **What changed today:**
- **What's blocked:**
- **Decisions waiting, and who makes each:**

| Agent task still running | Owner | Reviewer on the next site | May the next site act on the result, or wait for the owner? |
|---|---|---|---|
| | | | |

## Part 6: Launch and Incident War Room (Plays 11.7 and 12.5)

Open one call and one chat channel for a launch day or a serious incident, and close them when the decider says so.

- **Decider:** [name] · **Coordinator:** [name] · **Update interval:** [thirty minutes as a starting point]
- **AI scribe:** keeps the timeline from the war room chat and drafts each update. Every timeline entry cites its source. The coordinator checks each draft against the chat before it goes out.

| Blocker | Owner | Next step | Status |
|---|---|---|---|
| | | | |

After the room closes, the timeline is the input to the retrospective (Play 11.8).

## Part 7: Executive Readout (Plays 1.4, 7.5, and 17.1)

| Stage | Median days before | Median days now | Change |
|---|---|---|---|
| Request and spec | | | |
| Build | | | |
| Review | | | |
| Test | | | |
| Approvals | | | |
| Release | | | |
| Total | | | |

**Projects compared:** [number before], [number now], of the same kind

- **AI and build cost per merged change (Play 7.1):**
- **Change failure rate and recovery time, by author type and kind of change (Play 12.4):**
- **The wait to fix next, with its cost and expected effect:**
- **PMO contribution:** waits removed, corrections in AI drafts, unknowns resolved before a decision, and launches held on evidence, each measured against the Play 1.1 baseline.
- **Other changes in the same period that share the credit, such as staffing or tools:**

## Part 8: Board Report (Play 17.5)

- **What we promised last time, and what happened:**
- **Since the last report:** change in lead time, stability, and AI cost per unit, with one sentence on the cause of each.
- **What we need from the board:** [a decision, or "nothing this quarter"]
- **Launches that matter:**

| AI risk | Owner | Status |
|---|---|---|
| Provider concentration | | |
| Model retirements due in the next two quarters (Play 13.4) | | |
| AI incidents with customer impact | | |
| Open compliance reviews | | |

Use the measures the executives already use (Play 2.7), so the board sees the same numbers.

## Part 9: Operating Rhythm After Day 90 (Play 17.5)

| Cadence | Item | Owner |
|---|---|---|
| Weekly | Checked brief, asks-only steering meeting, and stability and cost measures | |
| Monthly | Evaluation set review, drift results, agent audit-log review, on-call load | |
| Quarterly | Decision-rights table ([Appendix E](decision-rights.md)), charter, task sort, AI tool and project review, board report | |
| Yearly | Review the rhythm itself and the AI risk appetite (Play 17.3) | |

## Part 10: Shared People, by Fortnight (Play 6.2)

List anyone two or more programs need in the same two weeks. The days come from each program's plan, and the days available come from the person's manager.

| Person | Program 1 | Program 2 | Program 3 | Days wanted | Days available | Decision, and who made it |
|---|---|---|---|---|---|---|
| Security reviewer | | | | | | |
| Evaluation owner | | | | | | |
| Privacy or legal reviewer | | | | | | |
| Release manager | | | | | | |
| Change window slots | | | | | | |

## Part 11: Communication Plan (Play 6.3)

| Who | What they care about | What they decide | What they hear, and how often | Who tells them | May AI draft it? |
|---|---|---|---|---|---|
| Sponsor | | | Weekly brief, and each ask | | Yes, checked by [name] |
| Finance | | | Monthly forecast | | Yes, from finished numbers |
| Partner teams | | | Dependency dates, when one moves | | Yes |
| Change board | | | Standard changes, monthly sample | | Yes |
| Support | | | What changes for customers, two weeks ahead | | Yes |
| Customers with contracts | | | AI behavior changes (Play 11.14) | | Yes, with legal's approval |
| Staff whose work changes | | | What they lose, and when they'll know more (Play 17.4) | Their own manager | No |

Review it when a date moves, since the people who need to hear about it are the ones most often missed.

## Prompts

- **Status (Play 2.1):** "Here are the rating definitions, then the exports and last week's report. Give every row in the export its own row in your answer, and skip none. Rate every item, citing the ticket, pull request, or run behind each rating, dated before [review date]. Where you find no evidence, write [CONFIRM: evidence] instead of a color. Copy dates and days late from the export, and don't calculate any. Don't write minor, slight, or on track. Use the number. List the changes since last week."
- **Handoff (Play 2.6):** "From today's tracker changes, pull requests, and chat, draft the handoff: what changed, what's blocked, decisions waiting, and agent tasks still running with their owners. Cite the source for each line."
- **War room update:** "From the war room chat since [time], update the timeline with a source for each entry, and draft a status update: what's known, what's being done, and the next update time. Don't state a cause the chat doesn't state."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for Plays 2.1, 2.2, 2.6, 6.3, and 6.4. They cover the status review, the standup blocker log, early-warning signals, the handoff, and completion by sprint.
