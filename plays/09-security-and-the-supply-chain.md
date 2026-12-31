# Chapter 9: Security and the Supply Chain

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 9.1: Block unapproved packages, licenses, and package names that AI tools invent.

**When:** each time a change adds a package, with a weekly review of the blocked list

**Who:** platform team, at the release manager's request

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

**Skill:** [`tpm-9-1-new-package-check`](../skills/tpm-9-1-new-package-check/SKILL.md)

### Prompt

```text
Review this request for a new package. Use only the registry data I pasted. Don't rely on what you remember about the package.

Package name, version and why it's needed: [paste]
Registry data: first published, versions, maintainers, downloads, repository link, license: [paste]
Our approved packages and blocked licenses: [paste]

Answer:
1. Does the registry data show this exact name exists? Quote it.
2. Is the name one or two characters from a well-known package in the approved list?
3. Age, number of maintainers, downloads, and which fall below our limits: [limits]
4. Is the license allowed?
5. Does an approved package already do this? Name it.
6. Verdict: APPROVE, REFUSE or ASK SECURITY, with the deciding fact.

Rules:
- If a fact isn't in the pasted data, write NOT SHOWN, and don't approve.
```

### Checklist

- [ ] Every install goes through the proxy, including on agent machines
- [ ] Package exists, under the exact name, in the registry we expect
- [ ] Older than the minimum age
- [ ] License on the allowed list
- [ ] A person approved the new dependency, by name
- [ ] Lockfile entry in the same change, with lockfiles and package settings protected by code owners
- [ ] Blocked requests reviewed weekly for names agents keep suggesting

## Play 9.2: Check AI-written pipeline and infrastructure code before it merges.

**When:** each time a change touches a pipeline or infrastructure file

**Who:** platform team, at the release manager's request

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

**Skill:** [`tpm-9-2-infra-change-review`](../skills/tpm-9-2-infra-change-review/SKILL.md)

**Skill:** [`tpm-9-2-policy-gap-check`](../skills/tpm-9-2-policy-gap-check/SKILL.md)

### Prompt

```text
Review this infrastructure or pipeline change for what it lets someone do. Read the plan first, then the code.

Plan output: [paste]
Diff: [paste]
What the ticket asked for: [paste]
Policy check results: [paste]

Give:
1. each permission, network path or secret that becomes more open, before and after;
2. each check, test or approval that's removed, skipped or made optional;
3. third-party actions or images that aren't locked to an exact version;
4. anything in the plan the ticket didn't ask for;
5. the narrowest change that would still meet the ticket.

Rules:
- Quote the plan line for each finding.
- If the plan is missing, stop and write NO PLAN. Don't review the code alone.
```

### Checklist

- [ ] Plan attached and read, not only the diff
- [ ] No wildcard permissions, public storage, or turned-off encryption
- [ ] Third-party actions locked to an exact commit
- [ ] No check or approval removed to make a step pass
- [ ] Untrusted code never runs where secrets are available
- [ ] Platform code owner approved

### Prompt: Central Policy Gaps

```text
Compare our repositories with the central merge policy and list the gaps. Don't change any setting.

Policy rules, numbered: [paste]
Export of each repository's rules, required checks and code owners: [paste]
Approved exceptions with end dates: [paste]

Give one table: repository, rule missing or weaker, whether an approved exception covers it, and the exception's end date.
Then list:
1. repositories with no rules at all;
2. exceptions past their end date;
3. accounts that can bypass the rules, people and agents separately;
4. three test changes that should fail, one for each rule with the most gaps.

Rules:
- A rule that's present but not required counts as missing.
- If the export lacks a setting, write NOT SHOWN.
```

### Checklist: Central Policy Gaps

- [ ] One policy applies to every repository, including new ones
- [ ] Exceptions approved by the release team, with an end date
- [ ] Pipeline, deployment, agent instruction, and code owner files protected
- [ ] No agent identity on any bypass list
- [ ] Each gate tested with a change that should fail
- [ ] Failed tests turned into a fix with an owner

## Play 9.3: Keep agents that read untrusted input away from secrets and write access.

**When:** before any agent reads text that outsiders can write

**Who:** platform team, with security

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-9-3-agent-access-combinations`](../skills/tpm-9-3-agent-access-combinations/SKILL.md)

### Prompt

```text
Check each agent in this register for a dangerous combination of access. Don't assume an instruction to the agent is a control.

Register: agent, what it reads and who can write that text, data it can reach, actions and tools it has, approval steps: [paste]

For each agent answer YES or NO with the line that shows it:
A. Reads text an outsider can write
B. Can reach private data or secrets
C. Can send, publish, merge or change something

Then, for each agent with A, B and C:
1. one sentence an attacker could hide in the text, and what it would cause;
2. how to split the task so no step has all three;
3. where a person approves.

Rules:
- Count links, images and form posts as ways to send data out.
- "The prompt tells it not to" doesn't change a YES.
```

### Checklist

- [ ] Every agent that reads outside text is on the list
- [ ] No agent has outside text, private data, and a way to send at once, unless security signed the exception
- [ ] Read step returns fixed fields, not free text, to the next step
- [ ] Person approves anything that's sent or published
- [ ] No long-lived secrets within the agent's reach
- [ ] Tool calls logged and kept

## Play 9.4: Sign builds, and record which person or agent produced each change.

**When:** in every build, then again before each deployment

**Who:** platform team, at the release manager's request

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

**Skill:** [`tpm-9-4-release-record-check`](../skills/tpm-9-4-release-record-check/SKILL.md)

**Skill:** [`tpm-9-4-key-access-check`](../skills/tpm-9-4-key-access-check/SKILL.md)

### Prompt

```text
Check that this release's records answer an auditor's questions. Use only the records pasted here.

Build record: [paste]
Agent tool's task log (commit or pull request, agent identity, starter): [paste]
Commits since the last release, with trailer lines and review approvals: [paste]
AI configuration version and evaluation result, if any: [paste]

For each commit give: written by a person or which agent, started by (from the agent tool's log, never from a commit trailer alone), approved by (from the review approvals), and whether the approver is a different person.
Then list:
1. commits with a missing or unclear field;
2. commits where the starter and the approver are the same;
3. commits where the Started-by trailer disagrees with the agent tool's log;
4. whether the build record's source commit matches the release tag;
5. the questions these records can't answer.

Rules:
- Don't fill a gap from commit style or wording. Write MISSING.
```

### Checklist

- [ ] Signature and build record created in the pipeline, stored with the artifact
- [ ] Source commit in the record matches the release tag
- [ ] Agent, starter, and approver on every agent change
- [ ] Starter and approver are different people, with names taken from the agent tool's log and the code host's review record
- [ ] AI configuration version included
- [ ] Deployment stops when verification fails

### Prompt: Signing Keys and Store Accounts

```text
Turn this access export into a quarterly check for signing keys and store accounts.

Access list per key and account, with people, service accounts and agents: [paste]
Current staff list with roles: [paste]
Uses last quarter, with who requested and who approved: [paste]

List:
1. people on the access list who aren't on the staff list, or changed role;
2. keys or accounts one person or one machine can use alone;
3. uses where the requester and the approver are the same;
4. any agent or shared account with access;
5. accounts with fewer than two administrators.

Rules:
- Report exact names from the lists. If a name might match, write CHECK.
- Don't suggest removing the last administrator.
```

### Checklist: Signing Keys and Store Accounts

- [ ] Keys held in a hardware-backed store or a signing service
- [ ] Two named people approve each production signing
- [ ] Store accounts owned by the company, with two or more administrators
- [ ] No agent identity has access, proved with a test request
- [ ] Alert fires on a refused attempt
- [ ] People who left or moved removed this quarter

## Play 9.5: Keep a fast hotfix path that still runs security checks and signing.

**When:** before the next emergency, then at every use of the path

**Who:** release manager, with the platform team

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md) · [Client release checklist](../release/client-release-store-submission-and-hotfix-checklist.md)

### Prompt

```text
Review last quarter's uses of the hotfix path.

Log: date, reason given, what changed, author type, checks run, minutes from start to production, outcome: [paste]
Our definition of an emergency: [paste]

For each use say: MET THE DEFINITION or DIDN'T, with the reason.
Then give:
1. any use where a security check, secret scan or signing step didn't run;
2. the step that took longest in most uses;
3. fixes that had to be fixed again;
4. uses from the same team or the same cause, as a pattern;
5. follow-ups still open past their date;
6. for security fixes, supported versions that haven't received it.

Rules:
- A missing check is a finding even if the outcome was fine.
```

### Checklist

- [ ] Definition of an emergency written down, with who can declare one
- [ ] Package, policy, and secret checks and signing still run
- [ ] Full test run started in parallel, with someone watching the result
- [ ] AI problems: last good configuration restored or feature turned off first
- [ ] Security fixes landed in every supported version
- [ ] Each use reviewed within a week
