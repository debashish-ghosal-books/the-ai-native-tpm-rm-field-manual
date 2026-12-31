# Merge-Time and Supply-Chain Policy Pack

From *The AI-Native Technical Program Manager's Field Manual*, Appendix F.

This pack lists the rules that every repository's pipeline runs, written in plain language so the platform team can turn each one into policy code for the tools it uses. An agent can ignore or misread its instructions. The instructions still repeat each rule, and the code host or the pipeline enforces it. The release team approves every exception, and each exception has an owner and an end date. See Chapters 3, 8, and 9.

## Part 1: Merge Checklist (Play 8.2)

Start from the team's definition of done (EM Field Manual Play 3.11) and add these release items.

- [ ] Every behavior change goes out behind a flag, with both states tested.
- [ ] The change includes a release note and a rollback note.
- [ ] An interface change passed the contract check (Play 5.1).
- [ ] Every test that counts toward verification traces to an acceptance criterion, and a person reviewed each AI-written test's assertions against its criterion (Play 8.4).
- [ ] For an agent change, the person who started the agent counts as the author, and a second person approved. The description lists the commands the agent ran and their results, and the reviewer reran one of them.

## Part 2: Central Merge-Time Rules (Plays 3.2, 8.1, 8.3, and 9.2)

| Rule | Enforced in | Exceptions |
|---|---|---|
| Agents pick up only tickets in the agent-ready state, and only people move a ticket into it (Play 8.1) | Tracker permissions | None |
| Changes on a program's critical path merge through a queue that tests them against the latest main branch. Hotfixes get a priority lane, and agent changes don't jump the queue | Code host | Hotfix lane |
| Open agent pull requests per reviewer or team stay at or under the limit, and agents hold new work at the limit (Play 8.3) | The system that assigns agent tasks | [limit per team] |
| The code host protects the paths for CI configuration, deployment files, and code owner files, and an agent change to them needs a named code owner's approval (Play 9.2) | Code host | None |
| Agents may create branches, open and update their own pull requests, run tests, comment, and read the registry and context files (Play 3.2) | Code host and pipeline | None |
| Agents may not approve, merge, change branch protection or pipeline secrets, or deploy to production (Play 3.2) | Code host and pipeline | None |
| An agent change needs approval from a code owner who isn't the person who started the agent (Play 3.2) | A required check on every submitted review and in the merge queue compares the approver with the starter in the agent tool's own log, and the pipeline checks the same pair before deployment (Play 9.4) | None |
| A build moves toward release only when verification and evaluation results for its tier pass (Plays 8.4 and 13.2) | Pipeline | None |

Test each rule by trying to pass a change that should fail it (EM Field Manual Play 5.9). Review the audit log each month for any merge or approval by an agent identity.

## Part 3: Supply-Chain Rules (Plays 9.1 to 9.5 and 10.1)

| Rule | Enforced in | Exceptions |
|---|---|---|
| Every package install, in builds and on developer and agent machines, goes through the proxy registry (Play 9.1) | Network and package configuration | None |
| The proxy blocks a new package if it's unknown or unapproved, has a license you don't accept, or came out within the last [days, seven as a starting point]. For npm 11.10 or later, `min-release-age=7` in `.npmrc` repeats the rule locally when `.npmrc` is protected by code owners, while the proxy enforces it (Play 9.1) | Proxy registry, and code-owner-protected package settings | Approved by [role] |
| A person approves every new dependency, and a build fails when a dependency has no lockfile entry (Play 9.1) | Pipeline | None |
| Optional where legal requires it: AI-written and agent changes run a snippet-matching scan against public open source code, and matches under restricted licenses go to legal or the open source office | Pipeline | Decision recorded with the change |
| Infrastructure code has no wildcard permissions and no public storage, and encryption is on by default (Play 9.2) | Pipeline policy check | Approved by the platform team |
| Third-party CI actions point to an exact commit, through the code host's workflow lockfile or a full commit hash. Tokens get the least privilege the job needs, and no pattern runs untrusted code while secrets are available (Play 9.2) | Pipeline policy check | None |
| The pull request includes the infrastructure plan, and a platform code owner approves every change to these paths (Play 9.2) | Pipeline and code host | None |
| No long-lived secrets in pipelines. Jobs get credentials for one run through federation, and each agent task gets its own credential scoped to the task | CI and cloud identity | None |
| Secret scanning runs on every change and on agent outputs, and a finding blocks the merge. Outside pipelines, rotate any long-lived secret an agent could ever read, such as one on a laptop | Pipeline | None |
| An agent that reads text outsiders can write must not have both private data and a way to write or send. Split the task where one does (Play 9.3) | Agent register and permissions | Signed by security. The agent reads only what the signed-in user may see, and replies only to that user |
| Every model file has a recorded source, license, checksum, and format, and the build verifies the checksum. Unapproved AI components block the build | Pipeline | None |
| The pipeline signs every release artifact, with two named people approving each production signing or store publication, and each artifact has two records. The build record lists the source commit, the build steps, and the AI configuration version. The source record shows who wrote, started, and approved each change, with agents named. Deployment blocks on a failed check, or when the starter and the approver are the same person (Play 9.4) | Pipeline, code host, and deployment | None |
| The hotfix path keeps the package checks, policy checks, secret scanning, and two-person signing. The pipeline logs every use, and a person reviews each one within a week (Play 9.5) | Pipeline | None |
| An urgent prompt fix runs the must-refuse cases, the past failures, and the affected category before release. It needs a second person's approval and gets the full evaluation run the same day (Play 9.5) | AI configuration pipeline | None |
| Agent identities can't access the key store or the store accounts, and both raise an alert when an agent tries to open them (Play 9.4) | Key store and store accounts | None |

## Part 4: Agent Register (Plays 3.2 and 8.7)

| Agent | Owner | Identity | Permissions | Pinned agent and model version | Instruction files | Systems it can reach | Monthly cost | Last reviewed |
|---|---|---|---|---|---|---|---|---|
| | | | | | | | | |

Refuse to create an agent identity without an owner. Treat a new agent version, a new model behind it, or an edit to a shared instruction file as a release. Try it with one pilot team, and compare change failure rate, rework, retries per merged change, review findings, and cost per task before and after. Then widen it, and keep the last version ready to restore.

## Part 5: Lines for Agent Instruction Files (Play 9.1)

Put these lines in the instruction file of every repository and starter template, so agents read them, though the pipeline enforces each one.

- Ask before adding a dependency, and add it to the lockfile.
- Don't copy code from outside sources without recording where it came from.
- Put every behavior change behind a flag, and write a release note and a rollback note.
- List the commands you ran and their results in the pull request description.
- Don't change CI configuration, deployment files, code owner files, or branch protection.
- Breaking interface changes go to the next version, and the API owner approves any change to the specification (Play 14.1).

## Part 6: Starter Template Contents

- [ ] A pipeline with the central gates from Parts 2 and 3
- [ ] A flag setup, with both states tested
- [ ] A rollback runbook stub
- [ ] Standard health metrics
- [ ] The merge checklist from Part 1 in the pull request template
- [ ] The agent instruction file with the lines from Part 5

## Prompt

- **Gate test plan (Play 9.2):** "Here are the merge-time rules for our repositories. For each rule, describe a change that should fail it, so we can confirm the gate blocks it. Don't write the change; describe it."

[Appendix N](../ai-setups/sdlc-squad-setups-by-play.md) gives the sdlc-squad skills for Plays 8.1, 8.2, and 8.4. They cover stories that agents may start, the pre-review gate the author runs, pull request descriptions with rollback notes, test cases traced to criteria, and the redaction rules.

*EM Field Manual* is *The AI-Native Engineering Manager's Field Manual*, by the same author ([amazon.com/dp/B0HTYDWN6H](https://www.amazon.com/dp/B0HTYDWN6H)).
