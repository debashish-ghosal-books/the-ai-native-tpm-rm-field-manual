# Dependency Contract Template

From *The AI-Native Technical Program Manager's Field Manual*, Appendix B.

Use these templates for every dependency between teams and every interface that more than one team uses. Keep the contract as fields in the tracker and the interface entry in the registry, so the status report, the conflict check, and agents read the same record. People supply every date and owner, and an AI session never fills either one. See Chapters 5 and 14.

## Dependency Contract (Plays 5.2 to 5.4)

| Field | Entry |
|---|---|
| ID | DEP-[n] |
| Deliverable | |
| Interface file | [path and version in the provider's repository] |
| Provider's committed date | [date, from the providing team in writing, or "unconfirmed"] |
| Consumer's needed-by date | |
| Cost of a week's delay | [from the product owner, never from a model] |
| Fallback, written as an action | [for example, "ship behind a flag with the old flow"] |
| Owners | [named person at the provider], [named person at the consumer] |
| *Computed:* slack | [working days between the two dates, or "unknown"] |
| *If used:* stub | [stub, its flag, and its removal task with owner and date] |
| *Last confirmed by the provider* | [date] |

Flag every link with under five working days of slack (a starting point) or unknown slack. [Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skill that builds the dependency table, computing slack only from dates that teams supplied.

## Escalation (Play 5.4)

An agent checks four triggers each morning and drafts the escalation when one trips. You read it, talk to the providing team first, and send it the same day if that doesn't fix it.

| Trigger (starting points) | Who hears first | What you ask for |
|---|---|---|
| Slack under five working days, and the provider's work hasn't started | The provider's engineering manager | A start date, or the fallback |
| No confirmation of the date in 14 days | The provider's named owner | A yes, or a new date |
| The provider moves its date past the needed-by date | Both engineering managers | Which of the two dates moves |
| The committed date passes without delivery | Their common leader | The fallback today, and who pays for the delay |

> **Blocked dependency: DEP-[n], [deliverable]**
> Committed date: [date] · Needed-by date: [date] · Slack left: [days]
> Programs it blocks: [programs and milestones]
> Cost of delay: [cost per week, from the product owner]
> Options: [option and the date it gives], [option and the date it gives]
> Decision needed from [leader] by [date and time].

Log each escalation and its outcome for the next planning cycle.

## Interface Registry Entry (Plays 5.1 and 5.9)

| Interface | File and version | Owner | Consumers, confirmed by each team | Contracts that use it | Last reviewed |
|---|---|---|---|---|---|
| | | | | | |

An agent can build the first consumer list from code search and the dependency graph. Each consumer team confirms or corrects its entry, and the owner reviews the registry each quarter.

## Breaking-Change Checklist (Plays 5.1 and 14.1 to 14.3)

- [ ] The provider's pipeline compares every changed interface file with the registered version, using a tool built for the format, and fails on a break. For OpenAPI, `oasdiff breaking [registered file] [new file] --fail-on ERR`. For Protobuf, `buf breaking --against '.git#branch=main'`.
- [ ] Removed or renamed fields, changed types, new required inputs, changed error codes, and tighter limits are classed as breaking (Play 14.1).
- [ ] Every AI-generated field in a response has a published structure with types, allowed values, and maximum lengths, and a change in any of them is breaking. A response that fails validation returns the defined fallback (Play 14.2).
- [ ] Tool definitions for customers' AI agents are versioned, and a removed tool or a renamed parameter is breaking. The agent task evaluation set passes on the new definitions (Play 14.3).
- [ ] An intended break ships in steps: add the new field or version, move the consumers, and remove the old one only when the registry and the call logs show no consumer still uses it (Plays 5.1 and 14.6).
- [ ] The API owner approved the specification change, and the rule is in the agent instruction files of every repository that serves the API (Play 14.1).

## Change Notice (Play 5.1)

An AI session drafts the notice from the diff and the consumer list, and the provider edits it before it goes out.

- **Interface and versions:**
- **What changes,** from the diff**:**
- **Affected call sites** found by code search, with file paths**:**
- **Migration pull requests,** one per consumer repository**:**
- **Dates:** new version available [date] · old version removed when no consumer still calls it
- **Provider contact:**

Code search misses some usages, such as dynamic calls and configuration, so each consumer team checks its own list.

## Migration Program Tracker (Play 5.5)

| Repository | Owner | Change link | State: merged, blocked, or needs a person | Due |
|---|---|---|---|---|
| | | | | |

Support for the old version ends on [date]. Escalate repositories that miss it by the rule in Play 5.4.

## Outside APIs (Play 5.6)

| API | Owning team | Changelog or notice feed | Version called | Last checked | Open tickets |
|---|---|---|---|---|---|
| | | | | | |

An agent checks the feeds on a schedule and opens a ticket with the notice, the date, the affected files, and a suggested change. Check its code search on a sample of notices, because a missed usage is the costly mistake. AI model providers follow Plays 5.7 and 13.4.

## API Version and Deprecation (Play 14.11)

| Version | Supported until | Notice sent | Sunset date in headers | Weekly usage by customer | Largest remaining users and account owner | Retirement sign-off |
|---|---|---|---|---|---|---|
| | | | | | | |

The product owner signs off in writing before a version retires.

## Prompts

- **Change notice (Play 5.1):** "Here are an interface diff and the registered consumers. Draft a change notice that says what changes, and list every call site you find for each consumer, with its file path. Mark any consumer where you found no call site, and don't guess one."
- **Outside API changes (Play 5.6):** "Here is the provider's changelog since [date]. For each changed endpoint or field, search the code and list every file that uses it. Say which changes you found no usage for."
- **Dependency chain summary (Play 5.10):** "Here is the computed dependency chain. Summarize which programs and milestones sit behind each dependency with no slack. Name only programs that appear in the chain."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for the dependency table and for designs that name breaking contract changes (Plays 5.2 and 14.1). The kit has no specification diff, so that check stays in the pipeline.
