# Steering Committee and Weekly Brief Templates

From *The AI-Native Technical Program Manager's Field Manual*, Appendix K.

Use these templates for the weekly brief, the steering meeting, the handoff between sites, the war room, the executive readout, and the board report. An AI session drafts each one from the exports, and a person checks it against the source before it goes out. Every number comes from a tracker query or a spreadsheet, and the model writes only the commentary. See Chapters 5 and 14.

## Part 1: Weekly Brief (Plays 1.1, 5.1, 5.2, and 5.9)

**Program:** [name] · **Week ending:** [date] · **Owner:** [name] · **Checked by:** [name] · **Rating:** [no greener than the reddest item on the critical path]

**1. Oldest blockers** (from the board, above anything the model wrote; ten as a starting point)

| Blocker | Age in days | Owner | Next step | Escalation |
|---|---|---|---|---|
| | | | | |

**2. Asks for the steering meeting**

| Ask | Owner | Needed by | Cost of not deciding |
|---|---|---|---|
| | | | |

**3. Every item in scope**

| ID | Type: milestone, epic, dependency, or risk | Rating | Evidence (ticket, pull request, or run, dated before the review) | Change since last week |
|---|---|---|---|---|
| | | | | |

**4. Leading signals** (Play 5.3): scope added since the start, review queue age, tickets reopened, rework on agent changes, slack used on dependencies, and evaluation scores against threshold for AI work.

**5. Open unknowns:** every `[CONFIRM]` item, verbatim, blocking first.

**Rating definitions,** given to the session before the data: green is on track against the baseline. Yellow is a named risk with an open mitigation and a named mitigation owner. Red is a missed milestone or no credible path, and a risk with no mitigation owner counts as red.

## Part 2: Check Before Sending (Plays 5.1 and 5.2)

- [ ] Every item in the export has a row, counted by type against the export, and any missing ID was looked up.
- [ ] Every red and yellow item, every item on the critical path, and a random sample of green items was checked against its source.
- [ ] Words such as "minor," "slight," or "on track" were replaced with the number they stand for.
- [ ] Every change the brief claims since last week appears in the data.
- [ ] Every correction is in the correction log.

**Correction log** (Plays 1.8 and 5.1)

| Date | Claim | Source that contradicted it | Reviewer |
|---|---|---|---|
| | | | |

A sudden rise in corrections points to a change in the data, the prompt, or the model version.

## Part 3: Steering Meeting (Play 5.9)

- **Sent:** the checked brief, a day ahead.
- **Length:** [thirty minutes as a starting point]. Cancel the meeting when there are no asks.
- **Agenda:** the asks, in order. Take each to a decision or a named next step.
- **Status questions:** in writing, to the brief's owner.

| Ask | Decision or next step | Owner | Date | Recorded in the brief |
|---|---|---|---|---|
| | | | | |

## Part 4: Dates as Ranges (Plays 5.6 and 5.7)

| Item | Kind of work | Remaining items | Median per sprint | Slowest recent sprint | Likely date | Cautious date | Confirmed by the team |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

Use only the sprints since the team's AI use settled. Customers and sales get the cautious end, and the teams get the likely end. An AI feature commits to its evaluation gate date, and the launch date follows once it passes (Play 9.13).

## Part 5: Handoff Between Sites (Play 5.5)

**From:** [site, person] · **To:** [site, person] · **Date:** [date]

- **What changed today:**
- **What's blocked:**
- **Decisions waiting, and who makes each:**

| Agent task still running | Owner | Reviewer on the next site | May the next site act on the result, or wait for the owner? |
|---|---|---|---|
| | | | |

## Part 6: War Room (Play 5.4)

- **Decider:** [name] · **Coordinator:** [name] · **Update interval:** [thirty minutes as a starting point]
- **AI scribe:** keeps the timeline from the war room chat, with a source for each entry, and drafts each update. The coordinator checks each draft against the chat before it goes out.

| Blocker | Owner | Next step | Status |
|---|---|---|---|
| | | | |

After the room closes, the timeline is the input to the retrospective (Play 7.4).

## Part 7: Executive Readout (Plays 1.8, 14.1, and 14.6)

| Stage | Wait before the AI rollout | Wait now | Change |
|---|---|---|---|
| | | | |

- **AI and build cost per delivered change** (Play 4.5)**:**
- **Change failure rate and recovery time, by author type and kind of change** (Play 8.7)**:**
- **The wait to fix next,** with its cost and expected effect**:**
- **What the PMO added:** waits removed, corrections in AI drafts, unknowns resolved before a decision, and launches held on evidence, each against the Play 1.3 baseline.
- **Other changes in the same period** that share the credit, such as staffing or tools**:**

## Part 8: Board Report (Play 14.5)

- **Since the last report:** change in lead time, stability, and AI cost per unit, with one sentence on the cause of each.
- **Launches that matter:**

| AI risk | Owner | Status |
|---|---|---|
| Provider concentration | | |
| Model retirements due in the next two quarters (Play 9.14) | | |
| AI incidents with customer impact | | |
| Open compliance reviews | | |

Use the measures the executives already use (Play 5.8), so the board sees the same numbers.

## Part 9: Operating Rhythm After Day 90 (Play 14.8)

| Cadence | Item | Owner |
|---|---|---|
| Weekly | Checked brief, asks-only steering meeting, stability and cost measures | |
| Monthly | Evaluation set review, drift results, agent audit-log review, on-call load | |
| Quarterly | Decision-rights table (Appendix E), charter, task sort, AI tool and project review, board report | |
| Yearly | Review the rhythm itself; review the AI risk appetite (Play 14.3) | |

## Prompts

- **Status (Play 1.1):** "Here are the rating definitions, then the exports and last week's report. Rate every item, citing the ticket, pull request, or run behind each rating, dated before [review date]. Where you find no evidence, write [CONFIRM: evidence] instead of a color. List the changes since last week."
- **Handoff (Play 5.5):** "From today's tracker changes, pull requests, and chat, draft the handoff: what changed, what's blocked, decisions waiting, and agent tasks still running with their owners. Cite the source for each line."
- **War room update (Play 5.4):** "From the war room chat since [time], update the timeline with a source for each entry, and draft a status update: what's known, what's being done, and the next update time. Don't state a cause the chat doesn't state."

Appendix N gives the sdlc-squad skills for the status review, the standup blocker log, early-warning signals, the handoff, and completion by sprint (Plays 1.1, 5.2, 5.3, 5.5, and 5.6).
