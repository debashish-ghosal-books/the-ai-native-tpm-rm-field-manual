# Dependency Contract Template

From *The AI-Native Technical Program Manager's Field Manual*, Appendix B.

Use these templates for every dependency between teams and every interface that more than one team uses. Keep the contract as fields in the tracker and the interface entry in the registry, so the status report, the conflict check, and agents read the same record. People supply every date and owner, and an AI session never fills either one. See Chapters 3 and 10.

## Dependency Contract (Plays 3.2 to 3.4)

| Field | Entry |
|---|---|
| ID | DEP-[n] |
| Deliverable | |
| Interface file | [path and version in the provider's repository] |
| Provider's committed date | [date, from the providing team in writing, or "unconfirmed"] |
| Consumer's needed-by date | |
| Slack | [days, "none," or "unknown"] |
| Fallback, written as an action | [for example, "ship behind a flag with the old flow"] |
| Provider owner | [named person] |
| Consumer owner | [named person] |
| Cost of delay per week | [from the product owner, never from a model] |
| Stub, if any | [stub, its flag, and its removal task with owner and date] |
| Escalation date | [needed-by date minus slack] |

Flag every link with no slack or unknown slack. Appendix N gives the sdlc-squad skill that builds the dependency table, computing slack only from dates that teams supplied.

## Escalation (Play 3.4)

An agent drafts the escalation the day the rule trips, and a person reads it and sends it to the two engineering managers and their common leader.

> **Blocked dependency: DEP-[n], [deliverable]**
> Committed date: [date] · Needed-by date: [date] · Slack left: [days]
> Programs it blocks: [programs and milestones]
> Cost of delay: [cost per week, from the product owner]
> Options: [option and the date it gives], [option and the date it gives]
> Decision needed from [leader] by [date and time].

Log each escalation and its outcome for the next planning cycle.

## Interface Registry Entry (Plays 3.1 and 3.8)

| Interface | File and version | Owner | Consumers, confirmed by each team | Contracts that use it | Last reviewed |
|---|---|---|---|---|---|
| | | | | | |

An agent can build the first consumer list from code search and the dependency graph. Each consumer team confirms or corrects its entry, and the owner reviews the registry each quarter.

## Breaking-Change Checklist (Plays 3.1, 10.1, 10.2, and 10.3)

- [ ] The provider's pipeline compares every changed interface file with the registered version, using a tool built for the format.
- [ ] Removed or renamed fields, changed types, new required inputs, changed error codes, and tighter limits are classed as breaking (Play 10.1).
- [ ] Every AI-generated field in a response has a published structure with types, allowed values, and maximum lengths, and a change in any of them is breaking. A response that fails validation returns the defined fallback (Play 10.2).
- [ ] Tool definitions for customers' AI agents are versioned, and a removed tool or a renamed parameter is breaking. The agent task evaluation set passes on the new definitions (Play 10.3).
- [ ] An intended break ships in steps: add the new field or version, move the consumers, and remove the old one only when the registry shows no consumer still calls it (Play 3.1).
- [ ] The API owner approved the specification change, and the rule is in the agent instruction files of every repository that serves the API (Play 10.1).

## Change Notice (Play 3.1)

An AI session drafts the notice from the diff and the consumer list, and the provider edits it before it goes out.

- **Interface and versions:**
- **What changes,** from the diff**:**
- **Affected call sites** found by code search, with file paths**:**
- **Migration pull requests,** one per consumer repository**:**
- **Dates:** new version available [date] · old version removed when no consumer still calls it
- **Provider contact:**

Code search misses some usages, such as dynamic calls and configuration, so each consumer team checks its own list.

## Migration Program Tracker (Play 3.5)

| Repository | Owner | Change link | State: merged, blocked, or needs a person | Due |
|---|---|---|---|---|
| | | | | |

Support for the old version ends on [date]. Escalate repositories that miss it by the rule in Play 3.4.

## Outside APIs (Play 3.7)

| API | Owning team | Changelog or notice feed | Version called | Last checked | Open tickets |
|---|---|---|---|---|---|
| | | | | | |

An agent checks the feeds on a schedule and opens a ticket with the notice, the date, the affected files, and a suggested change. Check its code search on a sample of notices, because a missed usage is the costly mistake. AI model providers follow Plays 9.1 and 9.14.

## API Version and Deprecation (Play 10.9)

| Version | Supported until | Notice sent | Sunset date in headers | Weekly usage by customer | Largest remaining users and account owner | Retirement sign-off |
|---|---|---|---|---|---|---|
| | | | | | | |

The product owner signs off in writing before a version retires.

## Prompts

- **Change notice (Play 3.1):** "Here are an interface diff and the registered consumers. Draft a change notice that says what changes, and list every call site you find for each consumer, with its file path. Mark any consumer where you found no call site, and don't guess one."
- **Outside API changes (Play 3.7):** "Here is the provider's changelog since [date]. For each changed endpoint or field, search the code and list every file that uses it. Say which changes you found no usage for."
- **Dependency chain summary (Play 3.9):** "Here is the computed dependency chain. Summarize which programs and milestones sit behind each dependency with no slack. Name only programs that appear in the chain."

Appendix N gives the sdlc-squad skills for the dependency table and for designs that name breaking contract changes (Plays 3.2 and 10.1). The kit has no specification diff, so that check stays in the pipeline.
