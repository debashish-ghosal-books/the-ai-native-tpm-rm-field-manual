# Merge-Time and Supply-Chain Policy Pack

From *The AI-Native Technical Program Manager's Field Manual*, Appendix F.

This pack lists the rules that every repository's pipeline runs, written in plain language so the platform team can turn each one into policy code for the tools it uses. Each rule names where it's enforced. A rule enforced only in an agent's instructions isn't enforced, so the instructions repeat a rule and the code host or the pipeline enforces it. The release team approves every exception, and each exception has an owner and an end date. See Chapters 6 and 12.

## Part 1: Merge Checklist (Play 6.2)

Start from the team's definition of done (Field Manual Appendix B) and add these release items.

- [ ] Every behavior change ships behind a flag, with both states tested.
- [ ] The change carries a release note and a rollback note.
- [ ] An interface change passed the contract check (Play 3.1).
- [ ] Every test that counts toward verification traces to an acceptance criterion, and a person reviewed each AI-written test's assertions against its criterion (Play 6.5).
- [ ] **For an agent change:** the person who started the agent counts as the author, and a second person approved. The description lists the commands the agent ran and their results, and the reviewer reran one of them.

## Part 2: Central Merge-Time Rules (Plays 6.1, 6.3, 6.4, 6.7, and 6.8)

| Rule | Enforced in | Exceptions |
|---|---|---|
| Agents pick up only tickets in the agent-ready state, and only people move a ticket into it (Play 6.1) | Tracker permissions | None |
| Changes on a program's critical path merge through a queue that tests them against the latest main branch; hotfixes get a priority lane, and agent changes don't jump the queue (Play 6.3) | Code host | Hotfix lane |
| Open agent pull requests per reviewer or team stay at or under the limit, and agents hold new work when it's reached (Play 6.4) | The system that assigns agent tasks | [limit per team] |
| CI configuration, deployment files, and code owner files are protected paths, and an agent change to them needs a named code owner's approval (Play 6.7) | Code host | None |
| Agents may create branches, open and update their own pull requests, run tests, comment, and read the registry and context files (Play 6.8) | Code host and pipeline | None |
| Agents may not approve, merge, change branch protection or pipeline secrets, or deploy to production (Play 6.8) | Code host and pipeline | None |
| An agent change needs approval from a code owner who isn't the person who started the agent (Play 6.8) | Code host | None |
| A build moves toward release only when verification and evaluation results for its tier pass (Plays 6.5 and 9.3) | Pipeline | None |

Test each rule by trying to pass a change that should fail it (Field Manual Play 5.9). Review the audit log each month for any merge or approval by an agent identity.

## Part 3: Supply-Chain Rules (Plays 9.10 and 12.1 to 12.8)

| Rule | Enforced in | Exceptions |
|---|---|---|
| Every package install, in builds and on developer and agent machines, goes through the proxy registry (Play 12.1) | Network and package configuration | None |
| A new package is blocked if it's unknown, unapproved, carries a license you don't accept, or was published within [days] (a starting point you tune) (Play 12.1) | Proxy registry | Approved by [role] |
| A person approves every new dependency, and a build fails when a dependency has no lockfile entry (Play 12.1) | Pipeline | None |
| AI-written and agent changes go through a snippet-matching scan, and matches under restricted licenses go to legal or the open source office (Play 12.2) | Pipeline | Decision recorded with the change |
| Infrastructure code has no wildcard permissions and no public storage, and encryption is on by default (Play 12.3) | Pipeline policy check | Approved by the platform team |
| Third-party CI actions are pinned to a full commit hash, tokens are least privilege, and no pattern runs untrusted code with secrets available (Play 12.3) | Pipeline policy check | None |
| The infrastructure plan is attached to the pull request, and a platform code owner approves every change to these paths (Play 12.3) | Pipeline and code host | None |
| No long-lived secrets in pipelines; jobs get credentials for one run through federation, and each agent task gets its own credential scoped to the task (Play 12.4) | CI and cloud identity | None |
| Secret scanning runs on every change and on agent outputs, and a finding blocks the merge. Any secret ever visible to an agent is rotated (Play 12.4) | Pipeline | None |
| Every model file has a recorded source, license, checksum, and format, and the build verifies the checksum. Unapproved AI components block the build (Play 9.10) | Pipeline | None |
| Every release artifact is signed and has provenance with the source commit, build steps, the identities that authored and approved each change, and the AI configuration version. Deployment blocks on a failed check (Play 12.7) | Pipeline and deployment | None |
| The hotfix path keeps the package checks, policy checks, secret scanning, and signing. Every use is logged and reviewed within a week (Play 12.8) | Pipeline | None |
| Agent identities are excluded from the key store and the store accounts, and any attempt to reach them raises an alert (Play 12.10) | Key store and store accounts | None |

## Part 4: Agent Register (Plays 6.9 and 6.10)

| Agent | Owner | Identity | Permissions | Pinned agent and model version | Instruction files | Systems it can reach | Monthly cost | Last reviewed |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Refuse to create an agent identity without an owner. Treat a new agent version, a new model behind it, or an edit to a shared instruction file as a release: try it with one pilot team, compare change failure rate, rework, retries per merged change, review findings, and cost per task before and after, then widen it. Keep the previous version ready to restore.

## Part 5: Lines for Agent Instruction Files (Plays 6.11, 12.1, and 12.2)

Put these lines in the instruction file of every repository and starter template, so agents read them. The pipeline still enforces each one.

- Ask before adding a dependency, and add it to the lockfile.
- Don't copy code from outside sources without recording where it came from.
- Put every behavior change behind a flag, and write a release note and a rollback note.
- List the commands you ran and their results in the pull request description.
- Don't change CI configuration, deployment files, code owner files, or branch protection.
- Breaking interface changes go to the next version, and the API owner approves any change to the specification (Play 10.1).

## Part 6: Starter Template Contents (Play 6.11)

- [ ] A pipeline with the central gates from Parts 2 and 3
- [ ] A flag setup, with both states tested
- [ ] A rollback runbook stub
- [ ] Standard health metrics
- [ ] The merge checklist from Part 1 in the pull request template
- [ ] The agent instruction file with the lines from Part 5

## Prompt

- **Gate test plan (Play 6.7):** "Here are the merge-time rules for our repositories. For each rule, describe a change that should fail it, so we can confirm the gate blocks it. Don't write the change; describe it."

Appendix N gives the sdlc-squad skills for stories that agents may start, the author's pre-review gate, pull request descriptions with rollback notes, test cases traced to criteria, and the redaction rules (Plays 6.1, 6.2, 6.5, and 12.4).
