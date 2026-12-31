# Chapter 3: Approvals That Mean Something

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 3.1: Decide which program decisions stay with people once AI drafts the evidence.

**When:** once per program, then a review each quarter

**Who:** TPM and release manager

**Use with:** [Decision rights](../program/decision-rights.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Help me build a decision table for one program.

Decisions we made in the last quarter, from minutes and change records: [paste]
What agents do today in this program: [paste]

For each decision write one row:
- the decision, as a question;
- what an agent may prepare;
- who ratifies it, as a role, with the name if I gave one;
- the evidence that person needs to see;
- whether a written threshold could decide it with no person, and what the threshold would be.

Rules:
- These always stay with a person: accepting a risk, changing a date another team owns, naming an owner, go or no-go, a promise to a customer, a written sign-off. Approving a routine change that automatic checks can fully test isn't on this list, so give its threshold.
- If nobody is named as decider in what I pasted, write NO DECIDER, even where a threshold could decide it. Don't suggest a person or a role.
- Merge rows that are the same decision in different words, and show me which ones you merged.
```

### Checklist

- [ ] Every row has one named person, not a committee
- [ ] Every row says what evidence the person needs
- [ ] Decisions with a clear threshold moved to an automatic check, with the rule approved in writing
- [ ] No row lets an agent commit another team's date, name an owner, or record a sign-off
- [ ] Deputies named
- [ ] Table published where agents and people both read it

## Play 3.2: Let agents open and test changes, and keep approval and merge with people.

**When:** before an agent gets access, then a log review each month

**Who:** release manager, with the platform team

**Schedule:** yes, once it has worked by hand

**Use with:** [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md)

**Skill:** [`tpm-3-2-agent-action-audit`](../skills/tpm-3-2-agent-action-audit/SKILL.md)

**Skill:** [`tpm-3-2-agent-register-review`](../skills/tpm-3-2-agent-register-review/SKILL.md)

### Prompt

```text
Review this month's pipeline audit log for agent actions that only people may take.

Agent identities, each with the date of its last action: [paste]
Actions agents may take: create a branch, open and update their own pull request, run tests, comment, read the registry and context files.
Everything else is not allowed.

List:
1. Every action by an agent identity that isn't on the allowed list: time, identity, action, target, link.
2. Every pull request approved by the person who started the agent that wrote it.
3. Every merge with no approval from a code owner.
4. Every agent identity whose last action was more than 60 days ago (and warn separately at 30 days). One with no date goes in this list as DATE NOT GIVEN.

Rules:
- Quote the log line for each finding.
- If the log can't show who started an agent, say so once, and list the pull requests affected.

Audit log: [paste]
```

### Checklist

- [ ] Each agent has its own service identity and short-lived credentials
- [ ] The code host refuses an approval or merge by an agent identity, and you tested it
- [ ] Approval must come from someone other than the person who started the agent, enforced on every submitted review and in the merge queue against the agent tool's own log
- [ ] Agents can't change branch protection, pipeline secrets, or production
- [ ] Rules that merge without a person, such as version bumps, are approved in writing and dated
- [ ] This month's log has been read, and findings sent to the agents' owners

### Prompt: Agent Register

```text
Compare our agent register with what's running.

Register (agent, owner, identity, permissions, instruction file, systems, monthly cost): [paste]
Service accounts and API keys found in the code host, pipeline and tracker: [paste]
Activity in the last 60 days: [paste]
Current staff list: [paste]

List:
1. Accounts or keys with agent activity that aren't in the register.
2. Agents whose owner isn't on the staff list.
3. Agents with no activity in 60 days.
4. Agents whose permissions go beyond what the register says.
5. Agents whose cost rose by more than [25%] on last quarter.

Rules:
- Quote the account name and the last activity date for each line.
- If you can't tell whether an account is an agent or an ordinary script, put it under "Ask".
```

### Checklist: Agent Register

- [ ] No agent identity can be created without an owner's name
- [ ] Every account found is in the register, or removed after its owner agrees
- [ ] Agents whose owner left have a new owner
- [ ] Each owner received this quarter's failures, review findings, and cost
- [ ] Permissions match the register

## Play 3.3: Test your approvers with planted errors.

**When:** a few times each quarter, and after any change to a packet or its prompt

**Who:** TPM or release manager

### Prompt

```text
Help me plan a fair test of a review step. Approvers know these tests happen.

Document type: [go/no-go packet / status report / evidence bundle]
Sample from a past release, with private details removed: [paste]
What the approver is supposed to check: [paste the checklist]

Suggest five errors to plant. For each one give:
- the exact line to change, with the old and new text;
- which check on the approver's list should catch it;
- what would have happened if it got through;
- how hard it is to spot: easy, medium, or hard.

Rules:
- Use errors that happen in real drafts: a date that contradicts its source, a missing row, a score below its limit, a sign-off by someone who hasn't signed, a risk with no owner.
- If the sample already fails one of the checks, say so first, and don't use that as a planted error.
- No trick wording, and no error the approver couldn't find from the evidence they were given.
- Don't suggest errors in audit, regulatory or safety records.
```

### Checklist

- [ ] Sponsor, internal audit, and HR agreed to the tests, and approvers were told
- [ ] One keeper holds the sealed log
- [ ] A hold on the item stops a missed error from going any further
- [ ] The test was revealed the same day, and the true version put back
- [ ] Results reported as counts by document type, with no names
- [ ] For each miss, the document changed first
- [ ] Nothing planted in audit evidence, a filing, a safety report, or a live go/no-go

## Play 3.4: Set a decision budget for each approver.

**When:** a count each week, a review each month, and before anyone's leave

**Who:** PMO lead

**Skill:** [`tpm-3-4-approver-load`](../skills/tpm-3-4-approver-load/SKILL.md)

### Prompt

```text
Analyze four weeks of approvals. Report by role, not by name.

Data (approver role, item type, time arrived, time opened if known, time approved or rejected): [paste]
Minutes a careful review takes, by type, as I measured them: [paste]

Show:
1. Items per approver per day: median and highest.
2. Item types where more than half were approved in less time than the careful review takes.
3. Types with no rejections in the period, with the count.
4. Any role that approves more than half of one type.
5. The three busiest hours of the day.

Then, for each type in list 2 or 3, say which of these fits and why: automatic check, batch into one decision, second approver, fewer open changes.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Show the count behind every percentage.
- Don't conclude that anyone was careless. The data shows load and time only.
```

### Checklist

- [ ] One careful review of each type timed by a person
- [ ] Budget worked out per approver: minutes set aside, divided by minutes per review
- [ ] Types with a clear threshold moved to automatic checks
- [ ] Two review blocks a day in each approver's calendar
- [ ] A deputy named for each approver, with the authority in writing
- [ ] Load per approver shown on the scorecard

## Play 3.5: Give every AI decision an expiry.

**When:** at every model, vendor, or exception approval, then a weekly check

**Who:** PMO lead

**Schedule:** yes, once it has worked by hand

**Skill:** [`tpm-3-5-decision-expiry-check`](../skills/tpm-3-5-decision-expiry-check/SKILL.md)

### Prompt

```text
Compare recorded decisions with today's facts. Report changes only.

Decision log (decision, owner, model version, price, terms date, evaluation result, rule relied on, end date, reopen triggers): [paste]
Today's facts, copied from the provider's deprecation page, price list and terms, our evaluation results, and legal's notes: [paste each with its date]

For each decision:
- state which recorded fact differs from today's, with both values and the source;
- say which trigger it meets, quoting the trigger;
- give the days left until its end date.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- If a fact isn't in what I pasted, write NOT CHECKED. Don't rely on what you remember about prices, models or laws.
- Don't recommend renewing or withdrawing. The owner decides.
- Put decisions past their end date first.
```

### Checklist

- [ ] Each AI decision records the model version, price, terms date, evaluation result, and rule it relied on
- [ ] Each one has an end date and at least two events that reopen it early
- [ ] The weekly check reads the provider's live pages, not a saved copy
- [ ] Every change opened a ticket for the decision's owner
- [ ] Owners renewed, changed, or withdrew within ten working days
- [ ] Nothing live was switched off only because a date passed
