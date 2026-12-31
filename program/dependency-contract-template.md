# Dependency Contract Template

From *The AI-Native Technical Program Manager's Field Manual*, Appendix B.

Use these templates for every dependency between teams and every interface that more than one team uses. Keep the contract as fields in the tracker and the interface entry in the registry. Then the status report, the conflict check, and the agents read one record. People supply the dates and the owners, and an AI session doesn't supply either one. See Chapters 5 and 14.

## Dependency Contract (Plays 5.2 to 5.5)

| Field | Entry |
|---|---|
| ID | D-[nnn] |
| Deliverable | |
| Interface file | [path and version in the provider's repository] |
| Provider's committed date | [date, from the providing team in writing, or "unconfirmed"] |
| Consumer's needed-by date | |
| Cost of a week's delay | [from the product owner, never from a model] |
| Fallback, written as an action | [such as "release behind a flag, with the old flow kept"] |
| Provider owner | [named person at the provider] |
| Consumer owner | [named person at the consumer] |
| *Computed:* slack | [working days between the two dates, or "unknown"] |
| *If used:* stub | [stub, its flag, and its removal task with owner and date] |
| *Last confirmed by the provider* | [date] |

Flag every link with under five working days of slack (a starting point) or unknown slack. For a trade with a team that doesn't report to you, enter both halves of the trade as linked rows with their own owners and dates (Play 5.4). For a launch across products on different calendars, record each product's release cutoff, freeze window, and flag owner alongside its row (Play 5.5). [Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skill that builds the dependency table, computing slack only from dates that teams supplied.

## Escalation (Play 5.3)

An agent checks four triggers each morning and drafts the escalation when one trips. Before it goes anywhere, you read the draft and talk to the providing team, and you send it the same day if that conversation doesn't fix the problem.

| Trigger (starting points) | Who hears first | What you ask for |
|---|---|---|
| Slack under five working days and the provider's work hasn't started, or slack under two working days in any state | The provider's engineering manager | A start date, or the fallback |
| No confirmation of the date in 14 calendar days | The provider's named owner | A yes, or a new date |
| The provider moves its date past the needed-by date | Both engineering managers | Which of the two dates moves |
| The committed date passes without delivery | Their common leader | The fallback today, and who pays for the delay |

> **Blocked dependency: D-[nnn], [deliverable]**
> Committed date: [date] · Needed-by date: [date] · Slack left: [days]
> Programs it blocks: [programs and milestones]
> Cost of delay: [cost per week, from the product owner]
> Options: [option and the date it gives], [option and the date it gives]
> Decision needed from [leader] by [date and time].

Log each escalation and its outcome for the next planning cycle.

## Interface Registry Entry (Play 5.1)

| Interface | File and version | Owner | Consumers, confirmed by each team | Contracts that use it | Last reviewed |
|---|---|---|---|---|---|
| | | | | | |

An agent can build the first consumer list from code search and the dependency graph. Each consumer team confirms or corrects its entry, and the owner reviews the registry each quarter.

## Breaking-Change Checklist (Plays 5.1 and 14.1 to 14.3)

- [ ] The provider's pipeline compares every changed interface file with the registered version, using a tool built for the format, and fails on a break. For OpenAPI, `oasdiff breaking --fail-on ERR [registered file] [new file]`. For Protobuf, `buf breaking --against '.git#branch=main'`.
- [ ] The check treats removed or renamed fields, changed types, new required inputs, changed error codes, and tighter limits as breaking (Play 14.1). A change of unit or meaning gets a new field name, because a schema check can't see a unit change in place (Play 5.1).
- [ ] Every AI-generated field in a response has a published structure with types, allowed values, and maximum lengths, and a change in any of them is breaking. A response that fails validation returns the defined fallback (Play 14.2).
- [ ] Each tool definition for customers' AI agents has a version number, and a removed tool or a renamed parameter is breaking. The evaluation set of agent tasks passes on the new definitions (Play 14.3).
- [ ] An intended break goes out in steps. First add the new field or version, then move the consumers. Remove the old one after the registry and the call logs show that the consumers have all moved off it (Plays 5.1 and 14.5).
- [ ] The API owner approved the specification change, and the rule is in the agent instruction files of every repository that serves the API (Play 14.1).

## Change Notice (Play 5.1)

An AI session drafts the notice from the diff and the consumer list, and the provider edits it before it goes out.

- **Interface and versions:**
- **What changes (from the diff):**
- **Affected call sites (from code search, with file paths):**
- **Migration pull requests (one per consumer repository):**
- **Dates:** new version available [date] · old version removed when no consumer still calls it
- **Provider contact:**

Code search misses some usages, such as calls built at runtime and names kept in configuration files. Each consumer team checks its own list for that reason.

## Migration Program Tracker (Play 5.6)

| Repository | Owner | Change link | State: merged, blocked, or needs a person | Due |
|---|---|---|---|---|
| | | | | |

Support for the old version ends on [date]. Escalate repositories that miss it by the rule in Play 5.3.

## Outside APIs (Play 5.7)

| API | Owning team | Changelog or notice feed | Version called | Last checked | Open tickets |
|---|---|---|---|---|---|
| | | | | | |

An agent checks the feeds on a schedule and opens a ticket with the notice, the date, the affected files, and a suggested change. Check its code search on a sample of notices, because a missed usage breaks in production after the provider makes the change. AI model providers follow Plays 5.7 and 13.4.

## API Version and Deprecation (Play 14.8)

| Version | Supported until | Notice sent | Sunset date in headers | Weekly usage by customer | Largest remaining users and account owner | Retirement sign-off |
|---|---|---|---|---|---|---|
| | | | | | | |

The product owner signs off in writing before a version retires.

## Prompts

- **Change notice (Play 5.1):** "Here are an interface diff and the registered consumers. Draft a change notice that says what changes, and list every call site you find for each consumer, with its file path. Mark any consumer where you found no call site, and don't guess one."
- **Outside API changes (Play 5.7):** "Here is the provider's changelog since [date]. For each changed endpoint or field, search the code and list every file that uses it. Say which changes you found no usage for."
- **Dependency chain summary (Play 5.9):** "Here is the computed dependency chain. Summarize which programs and milestones sit behind each dependency with no slack. Name only programs that appear in the chain."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for the dependency table and for designs that name breaking contract changes (Plays 5.2 and 14.1). The kit has no specification diff, so that check stays in the pipeline.
