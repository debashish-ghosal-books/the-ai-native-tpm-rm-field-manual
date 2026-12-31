# Client Release, Store Submission, and Emergency Hotfix Checklist

From *The AI-Native Technical Program Manager's Field Manual*, Appendix J.

Use this checklist for every mobile, desktop, TV, and console release. A build that has gone out stays on users' devices until they update. Run the checks before submission, and keep anything that might need a fast change on the server. Agents draft release notes, listing text, crash groups, and migration changes, and a person approves each one. Re-read the stores' AI rules each quarter and add any new rule to Part 3 (Play 15.4). See Chapter 15.

## Part 1: Train and Branch Cut (Plays 15.8 and 15.9)

| Item | Entry |
|---|---|
| Branch cut date | |
| Release owner | |
| Platforms on this train, and later stops (such as a console certification window) | |
| Store review times observed over recent releases | |
| Release freezes in the window | |
| Staged rollout steps per store | |
| Update curve: share of users on the new version by day | |

- [ ] Agents target the main branch only. After the cut, a change goes into the release branch only as a cherry-pick that a person approves, with a risk note.
- [ ] Every platform built on each change to shared code before the cut.
- [ ] Someone reviewed each client feature for parts that might need to change fast, such as AI prompts, copy, and pricing, and the server controls those parts.

## Part 2: Build Checks (Plays 15.1, 15.3, and 15.5 to 15.7)

- [ ] Every new screen and AI feature has a server switch, tested off and on. The fallback works with the server unreachable, and configuration-fetch fallbacks are counted (Plays 15.1 and 15.2).
- [ ] Prompts, model choice, and AI settings come from the server with a version number. Each on-device model has a server switch that falls back to a server model or turns the feature off (Play 15.1).
- [ ] The contract suite for each supported app version passed against the new server (Play 15.3).
- [ ] Download size and startup time are within budget per platform, counting AI SDKs and on-device models. On-device models download on first use, with checksums verified.
- [ ] Purchase, renewal, restore, and cancellation passed in each store's sandbox. The server enforces the AI limits of each plan (Play 15.5).
- [ ] No two experiments overlap on a screen without a tested combination. Prompt and model experiments passed the evaluation gate (Play 15.6).
- [ ] The build passed on the beta OS, and each behavior change that needs a decision has an owner.
- [ ] The full pre-certification pass ran for consoles and TVs, and the team attached the results to the release (Play 15.7).
- [ ] For managed desktops and store terminals, someone filled in the table below, and the installer works with the customer's own tools (Play 15.7).
- [ ] The pipeline uploads debug symbols for every build, including builds agents triggered (Play 15.2).

**Devices someone else controls** (Play 15.7)

| Customer or store group | Versions they run now | When updates can install | How long they test first | Network addresses open | AI features their admin switched off |
|---|---|---|---|---|---|
| | | | | | |

## Part 3: Store Submission (Play 15.4)

- [ ] The pipeline uploads the build and metadata, and the listing text is in version control.
- [ ] An agent drafted the "what's new" text from the merged changes, and a person approved it.
- [ ] Every claim about an AI feature matches the evaluation results (Play 11.6).
- [ ] For each AI feature, the data it sends and the provider it goes to match the consent screen and the in-app reporting, the store privacy disclosures say the same, and declining permission leaves the rest of the app working with the non-AI path shown.

**Store AI rules,** re-read each quarter:

| Store | Rule | What it requires of this app | Last re-read | Met? |
|---|---|---|---|---|
| Apple App Store | App Review Guidelines on sharing personal data with third-party AI (guideline 5.1.2(i)) | | | |
| Google Play | AI-Generated Content policy | | | |
| [other store or platform] | | | | |

## Part 4: Staged Store Rollout (Play 15.2)

The crash and AI error rates count only after [number] sessions on the new version (1,000 as a starting point).

| Signal, compared with the last version at the same stage | Pause threshold | Halt threshold |
|---|---|---|
| Crash-free session rate | | |
| New crash types | | |
| Configuration-fetch fallback rate (Play 15.1) | | |
| AI error rate | | |

The pipeline pauses or halts the rollout through the store's API and pages the release owner. Google Play can halt a staged rollout. The App Store's phased release has only a pause, and it covers automatic updates only. Users can still install the build by hand. For a bad build there, use the server switch (Part 2) or a new build. An AI session groups new crash reports by cause, with the stack traces and the changes most likely behind each group, and an engineer confirms before the fix starts.

## Part 5: Over-the-Air Updates (Play 15.4)

| Allowed over the air | Needs a store release |
|---|---|
| [bug fixes, copy] | [new features, new AI features] |

- [ ] The pipeline built and signed the update package, and it rolled out in stages with the halt rules from Part 4.
- [ ] The app records which update each device runs. Crash reports and support can then tell versions apart.

## Part 6: Emergency Hotfix (Plays 9.5, 15.1, 15.3, and 15.8)

1. For an AI problem, turn the feature off with the server switch first (Play 15.1).
2. If that isn't enough, take the hotfix path. It uses priority runners and runs the tests for the affected area, and it keeps every supply-chain check and two-person signing step (Plays 9.4 and 9.5).
3. An agent may draft the fix, and a person approves and merges it.
4. Request the store's expedited review where it applies (Play 15.8).
5. Roll out in stages with the halt rules from Part 4.
6. Force an upgrade only for a listed case (below), with a dismissible prompt first.
7. Review the use of the hotfix path within a week.

**Forced-upgrade cases** (Play 15.3): [a security flaw], [a broken purchase path], [an on-device AI model that the server can't turn off]. Account access, data export, and purchases keep working on blocked versions, and you test the upgrade screen on every platform before it's needed.

## Prompts

- **What's new (Play 15.4):** "From these merged changes, draft the 'what's new' text for users in plain language. Describe only changes a user will notice, and quote the evaluation summary for any claim about an AI feature."
- **Crash groups (Play 15.2):** "Group these crash reports by cause. For each group, give the count, a representative stack trace, and the merged changes most likely behind it, with links. Mark groups you can't tie to a change."
- **Certification changes (Play 15.7):** "Compare these two versions of the platform requirements, and list each requirement that was added, removed, or changed, quoting both versions." Use this only where the agreement with the platform owner allows sharing its documents with your AI provider.
