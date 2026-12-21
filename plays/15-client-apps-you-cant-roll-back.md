# Chapter 15: Client Apps You Can't Roll Back

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 15.1: Give every new client screen and AI feature a server-side switch, and keep prompts on the server.

**When:** before any new screen or AI feature goes into a client build

**Who:** app team, at the release manager's request

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Find what we couldn't change in this app without a new release.

Client code for the new screens and AI features: [paste]
What the server can control today: [paste]

List each of these with the file and line: prompts, model names, AI settings, limits, text that makes a promise to customers, screens with no switch, and web addresses.
For each give: what could go wrong with it, how long a fix would take through the store, and how to move it to the server.
Then write the test for three cases: switch off, switch on, server can't be reached.

Rules:
- A switch that needs an app update to take effect doesn't count.
- Put anything that talks to an AI provider directly from the app at the top.
```

### Checklist

- [ ] Every new screen and AI feature has a server switch
- [ ] No prompt, model name, or provider key inside the app
- [ ] Safe default shows something useful when the server can't be reached
- [ ] Tested with the switch on, off, and the server down
- [ ] On-device models have a switch too
- [ ] Time from "turn it off" to "off on a phone" measured

## Play 15.2: Halt a staged store rollout automatically on crash and AI error signals.

**When:** during every staged store rollout

**Who:** release manager, with the app team

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

**Skill:** [`tpm-15-2-crash-groups`](../skills/tpm-15-2-crash-groups/SKILL.md)

### Prompt

```text
Group these crashes from a staged rollout, and say whether the new version is worse.

Crash reports with stack traces, device, system version and app version: [paste]
Sessions per version and stage: [paste]
Changes in the new version: [paste]
Our thresholds: [paste]

Give:
1. crash-free sessions for both versions at the same stage, with counts;
2. groups by cause, with devices affected, first seen, and whether the old version has it;
3. for each new group, the change most likely behind it, and the frame in the trace that points there;
4. groups limited to one device or system version;
5. CONTINUE, PAUSE or HALT by our thresholds, and whether a server switch covers it.

Rules:
- If a trace has no symbols, say so. Don't guess the function.
- The same crash in both versions isn't a reason to halt.
```

### Checklist

- [ ] Debug symbols uploaded, or the release fails
- [ ] New version compared with the old one at the same stage
- [ ] Thresholds trigger the halt through the store's API
- [ ] AI call failures watched as well as crashes
- [ ] On Apple's store, a server switch ready, since a pause doesn't stop manual installs
- [ ] Release owner paged with the group, not only the number

## Play 15.3: Keep older app versions working against new servers.

**When:** at every server change an app depends on

**Who:** app team, at the release manager's request

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

**Skill:** [`tpm-15-3-old-app-version-check`](../skills/tpm-15-3-old-app-version-check/SKILL.md)

### Prompt

```text
Check whether this server change is safe for older versions of our app.

Server change, with requests and responses before and after: [paste]
Supported app versions with share of users, and the code each uses to read this response: [paste]

For each version give: what the user sees after the change, SAFE, LOOKS WRONG or BREAKS, and the line that shows it.
Then give:
1. share of users affected;
2. how the server can keep the old answer for old versions;
3. contract tests to add, one per version that differs;
4. when the old path could be removed, based on the share of users.

Rules:
- New values in a fixed list and longer text count as changes.
- If I didn't paste a version's code, write NOT CHECKED.
```

### Checklist

- [ ] Share of users per version known this month
- [ ] Contract tests run for every supported version
- [ ] Server knows the app version in each request
- [ ] AI answer formats have a version number
- [ ] Minimum version published, with a date for the next one
- [ ] Old paths removed when their users are gone

## Play 15.4: Automate store submissions, and check each store's AI rules before you submit.

**When:** before every store submission that touches an AI feature

**Who:** release manager

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

**Skill:** [`tpm-15-4-store-ai-rules-check`](../skills/tpm-15-4-store-ai-rules-check/SKILL.md)

### Prompt

```text
Check this release against the store rules I pasted. Quote the rule each time.

Store rules, copied today from the official pages: [paste]
AI features in this release: what each does, data sent, to whom, when, what the user is told: [paste]
Our privacy answers in the store listing: [paste]
Draft listing text and "what's new": [paste]

Give a table: rule, quoted text, what our release does, MEETS, DOESN'T MEET or ASK.
Then list:
1. screens the reviewer will need to see, and how to reach them;
2. notes for the reviewer, with a test account placeholder;
3. listing claims the feature doesn't support.

Rules:
- Use only the rules pasted. Yours may be out of date.
- If a rule could be read two ways, write ASK and give both readings.
```

### Checklist

- [ ] Store rules read from the official pages this quarter, with the date
- [ ] Consent asked before personal data goes to another company's AI
- [ ] In-app reporting built where the policy calls for it
- [ ] Privacy answers match what the feature really sends
- [ ] Person approved the listing text and release notes
- [ ] Reviewer notes explain how to reach the AI feature
- [ ] Submitted by the pipeline, not from one person's account

## Play 15.5: Set size and startup budgets that count AI SDKs and on-device models.

**When:** at every pull request, with a report at each release

**Who:** app team, at the release manager's request

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Explain a jump in app size or startup time.

Size report by component, before and after: [paste]
Startup timeline, before and after, on the same device: [paste]
Change description and new dependencies: [paste]
Budgets: [paste]

Give:
1. the five largest additions, in MB, with what brings each in;
2. what runs at startup that could wait until it's needed;
3. files that are included and not used;
4. options to get under budget, with the saving and what the user would notice;
5. what to write in an exception request, if none of them is enough.

Rules:
- Use the measured numbers. Don't estimate a saving without saying how.
```

### Checklist

- [ ] Budget per platform for download size and first screen
- [ ] Measured on every pull request, on an older device
- [ ] AI SDKs and models counted
- [ ] Models downloaded when first used, with the checksum checked
- [ ] Nothing AI-related loaded at startup
- [ ] Exceptions approved by name, with an end date

## Play 15.6: Test purchases, entitlements, and AI usage limits in the store sandboxes on every release.

**When:** at every release of an app that sells anything

**Who:** QA, at the release manager's request

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Write sandbox tests for our plans and their AI limits.

Plans with price, features and AI limits: [paste]
Purchase flows per store: [paste]
Where each plan and limit is checked, in the app or on the server: [paste]

Give tests for: buy, renew, fail to renew, upgrade, downgrade, cancel, refund, restore on another device, and share with family.
For each: steps, plan, what the user sees, what the server must record.
Add tests for each AI limit: last allowed use, first refused use, reset day, and an altered app.

Then list checks that exist only in the app.

Rules:
- A limit the server doesn't check is a failure, whatever the screen shows.
- Include the message the user reads at each limit.
```

### Checklist

- [ ] All purchase paths run automatically in each store's sandbox
- [ ] AI limits checked by the server
- [ ] First use over the limit shows a clear message with the reset date
- [ ] Restore brings back the used count as well as the plan
- [ ] Payment and plan code in the top risk tier
- [ ] AI use per plan compared with its limit after each release

## Play 15.7: Register every client experiment, including prompt and model experiments, and block untested combinations.

**When:** before any experiment starts on a client screen

**Who:** release manager, with product

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Check a proposed experiment against the ones already running.

Proposed: question, screens, what changes, users, start, end, measure: [paste]
Registry of running and planned experiments: [paste]

Give:
1. experiments that share a screen, a user group or a measure, with dates;
2. how each overlap could confuse the result, in one sentence;
3. the choice: wait until [date], split the users, or test the combination;
4. for a prompt or model experiment, whether an evaluation result is attached;
5. missing fields.

Rules:
- A prompt change counts as a change to the screen that shows the answer.
- No end date means it can't start.
```

### Checklist

- [ ] Prompt and model experiments registered like screen experiments
- [ ] One owner, the screens, the measure, and an end date for each
- [ ] Overlaps on a screen refused by the platform, not by memory
- [ ] Evaluation gate passed before a prompt experiment reaches users
- [ ] Losing version removed from the app after the end date
- [ ] Support can see which experiment a customer is in

## Play 15.8: Use over-the-air updates only within store rules, and put them through the same gates as a build.

**When:** before any update that doesn't go through the store

**Who:** release manager, with the app team

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Decide whether this update may skip the store, by our written rule.

Our rule: [paste]
The store's rule on downloaded code, copied today: [paste]
Change description and diff: [paste]

Give:
1. each change in the update, and the line of our rule that covers it;
2. anything a user would call new;
3. new data collected, sent or shown;
4. OVER THE AIR, STORE RELEASE or ASK LEGAL, with the deciding change;
5. if it's mixed, how to split it.

Rules:
- One change that needs the store sends the whole update there, unless it's split.
- Small doesn't mean allowed.
```

### Checklist

- [ ] Written rule approved by legal and the mobile lead
- [ ] Store's current rule read this quarter
- [ ] Same tests, signing, and stages as a build
- [ ] Built only by the pipeline
- [ ] Update number recorded with each crash and support ticket
- [ ] Halt rules from Play 15.2 apply

## Play 15.9: Build against new OS versions early, and let agents open the migration changes.

**When:** from the first beta of a new system version until its launch

**Who:** app team, at the release manager's request

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Sort what a new system version means for our app.

Platform's release notes, copied from the official page: [paste]
Build warnings and failing tests on the beta: [paste]
Features and permissions our app uses: [paste]

Give:
1. MECHANICAL: warnings with a direct replacement, grouped, with the documented new call;
2. BEHAVIOR: changes a user will notice, with the screen;
3. DECISION: things a person must choose, such as a new permission or a system AI feature, with who and by when;
4. anything that could stop the app from launching;
5. the order to work in, from today to [launch month].

Rules:
- One kind of fix per pull request.
- Quote the release note for each item. If there's none, write SEEN IN TESTS ONLY.
```

### Checklist

- [ ] Beta added to the build in its first week
- [ ] Full tests run on it weekly
- [ ] Agents fix one kind of warning per change, with a link to the notes
- [ ] Decisions listed with an owner and a date
- [ ] AI features tested against new system AI features
- [ ] Release supporting the new version on the launch calendar

## Play 15.10: Plan for devices someone else controls: managed desktops, store terminals, TVs, and consoles.

**When:** at program start for each device group, then at every build

**Who:** release manager

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

**Skill:** [`tpm-15-10-managed-device-plan`](../skills/tpm-15-10-managed-device-plan/SKILL.md)

### Prompt

```text
Build the update plan for devices we don't control.

Device groups: number, who manages them, versions installed, update windows, testing period, blocked addresses, freeze dates: [paste]
Our next three releases with dates: [paste]
AI features in them, and the addresses each one calls: [paste]

Give:
1. per group, the real date each release arrives, with the sum;
2. versions we have to keep supporting because of that;
3. requests to send each group, such as opening an address or approving an AI feature, with the last date to send them;
4. releases that miss a window, and the next one;
5. what to switch off for a group until its IT team agrees.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- The date it arrives is the window, not our release date.
- Unknown facts go in a list of questions per group.
```

### Checklist

- [ ] Every device group has a named decision maker
- [ ] Update windows, testing time, and freeze dates on the release plan
- [ ] Oldest version still installed is supported
- [ ] Admins can turn each AI feature off
- [ ] Addresses the AI feature calls approved ahead of time
- [ ] TV and console requirements checked on every change
- [ ] Rollback package tested on a managed device

## Play 15.11: Plan client releases on the fact that a shipped build stays on devices.

**When:** at release planning, and before you promise a date for a fix

**Who:** release manager

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Show how long a client fix takes to reach our users.

Last six releases: submitted, approved, rollout steps with dates: [paste]
Share of active users on each version by day after release: [paste]
Store freeze dates and our own: [paste]

Give:
1. review time: shortest, middle, longest;
2. days until 50%, 75% and 90% of active users have a version, per platform;
3. the sentence to use when someone asks for a date, with a range;
4. items in the next release that could change on the server instead: [paste feature list];
5. dates in the next quarter when a fix would be slower than usual.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Report the platforms separately.
- If 90% is never reached, say so.
```

### Checklist

- [ ] Review times and update speed measured from your own releases
- [ ] Promises to customers use the measured range
- [ ] Features checked for parts that should be on the server
- [ ] Store freeze dates on the calendar
- [ ] Expedited review request drafted in advance, with steps to reproduce
- [ ] Emergency path tested this half-year

## Play 15.12: Run one release train across client platforms, with a branch cut agents can't bypass.

**When:** at every release train

**Who:** release manager

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

**Skill:** [`tpm-15-12-cherry-pick-review`](../skills/tpm-15-12-cherry-pick-review/SKILL.md)

### Prompt

```text
Review cherry-pick requests for a release branch that's already cut.

Requests with description, diff, platforms and test results: [paste]
Days until submission: [number]
What's being tested now: [paste]

For each give: what breaks without it, how many users that affects, size and reach of the change, whether a server switch would do instead, and TAKE, SWITCH OFF INSTEAD or NEXT TRAIN.
Then list requests that touch the same files, and tests to repeat.

Rules:
- "It's ready" isn't a reason. A crash, lost data, a broken purchase or a legal need is.
- A change to shared code must be tested on every platform.
- The release owner decides.
```

### Checklist

- [ ] Cut date and time published, and kept
- [ ] Agents can write to main only
- [ ] Every cherry-pick has a reason, a risk note, and the release owner's approval
- [ ] All platforms built on each change to shared code
- [ ] Later stops, such as managed desktops, use the same build
- [ ] Number of cherry-picks per train tracked

## Play 15.13: Force upgrades only by written rule, with the AI cases spelled out.

**When:** once as a written rule, then each time someone asks for a forced upgrade

**Who:** release manager, with product

**Use with:** [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Check a forced-upgrade request against our written rule.

Rule: [paste]
Request: reason, versions affected, users on them, platforms, proposed date: [paste]
Share of those users whose device can't run the new version: [number or "not known"]

Give:
1. the line of the rule that applies, or NO LINE APPLIES;
2. the step to take before forcing, and whether it's been tried;
3. users affected, and how many can't update at all;
4. what they'd still be able to do;
5. the message for the dismissible prompt, then for the required one, under 30 words each.

Rules:
- If users can't update, say what they should do instead.
- Don't write a message that blames the user.
```

### Checklist

- [ ] Cases that justify forcing are written and approved
- [ ] Server switch tried first for AI problems
- [ ] Dismissible prompt shown before a required one
- [ ] Account, documents, purchases, and data export still work when blocked
- [ ] Fixed build already live in every store
- [ ] Upgrade screen tested on the oldest supported system
