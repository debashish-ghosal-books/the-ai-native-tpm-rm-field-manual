# Chapter 10: Compliance and Evidence

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 10.1: Set retention and access rules for prompt and response logs.

**When:** before an AI feature or agent starts logging, then each quarter

**Who:** TPM, with privacy

**Use with:** [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md) · [Merge and supply-chain policy pack](../policy/merge-time-and-supply-chain-policy-pack.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Find gaps in how we log AI prompts and answers. Don't ask for log contents.

Places AI text is stored: system, fields stored, retention, who has access: [paste]
Our data classes and retention rules: [paste]
Provider's terms on retention and training for the product and settings we use: [paste]

Give a table: place, highest data class it could hold, our rule, what's set today, gap.
Then list:
1. places where retention isn't set;
2. places with access wider than the rule;
3. places that keep full text where masked text would do;
4. provider settings to change, with the quoted term;
5. places likely missing from my list, such as error trackers, caches, chat tools and backups.

Rules:
- Classify by what the field could hold, not by what it usually holds.
- If a term isn't in the pasted text, write NOT STATED.
```

### Checklist

- [ ] Every place AI text is stored is on one list, including error trackers and backups
- [ ] Retention set and tested by looking for a record past its date
- [ ] Reads of full conversations are recorded
- [ ] Personal data masked before anything goes into the evaluation set
- [ ] Provider retention and training settings checked against the contract
- [ ] Agent transcripts covered by the same rules

## Play 10.2: Collect launch evidence from CI into an audit-ready bundle.

**When:** at every release, with a control map reviewed each year

**Who:** release manager, with the platform team

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md)

**Skill:** [`tpm-10-2-audit-summary`](../skills/tpm-10-2-audit-summary/SKILL.md)

### Prompt

```text
Write the audit summary for one release from its evidence bundle. An auditor will click every link.

Evidence bundle with a link for each record: [paste]
Control map: [paste]

For each control give: the control in plain words, MET, NOT MET or NO EVIDENCE, one sentence of fact, and the link.
Then list:
1. fields that are empty;
2. approvals where the author and approver might be the same person;
3. statements that rest on a summary instead of a raw record.

Rules:
- No statement without a link.
- NO EVIDENCE is a correct answer. Don't soften it.
- Don't write "compliant." A person decides that.
```

### Checklist

- [ ] Pipeline writes the bundle at release time, with nothing typed by hand
- [ ] Store is append-only for the retention period legal and your auditors set, and the delivery teams can't edit it
- [ ] Author and approver differ on every change
- [ ] Agent identities, prompt version, and model version included
- [ ] Reports copied in, not only linked
- [ ] Each control mapped to a field, reviewed with the auditors this year
- [ ] Ten random AI answers about a person explained from the record alone this quarter

## Play 10.3: Test AI features for unequal results across groups of people.

**When:** before launch and at each new model, then every quarter

**Who:** TPM, with legal and the feature's team

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-10-3-group-results`](../skills/tpm-10-3-group-results/SKILL.md)

### Prompt

```text
Compare this AI feature's results across groups.

Result that matters to the customer: [for example, answered correctly without a call]
Counts per group: group, people or conversations, successes: [paste]
Twenty failed cases from the lowest group, with personal data removed: [paste]

Give:
1. rate per group, and each rate divided by the best group's rate;
2. groups whose rate is under 80% of the best group's rate; groups five points or more below the best group's rate, marked DOUBLE THE SAMPLE; and groups with fewer than 100 cases, marked TOO FEW TO JUDGE;
3. what the failed cases have in common, each pattern with a count and two quotes;
4. for each pattern, whether the likely cause is the input handling, the prompt, the documents or the model, and the test that would tell;
5. five cases to add to the evaluation set.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Don't guess anyone's group from a name, spelling or address.
- Don't say the feature is fair or legal. Report the gaps.
```

### Checklist

- [ ] Legal agreed which groups to check and which data may be used
- [ ] Result measured is one the customer would care about
- [ ] Count shown next to every rate
- [ ] Gaps followed to a cause by reading failed cases
- [ ] Failing cases added to the evaluation set as their own category
- [ ] Check repeated after the fix and at each new model
- [ ] Result stored with the release evidence

## Play 10.4: Pre-approve compliance patterns for common AI use cases.

**When:** once per common AI use, then when a law changes or a provider changes its terms

**Who:** PMO lead, with legal and privacy

**Use with:** [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md) · [AI release checklist](../release/ai-release-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Check whether this AI feature fits one of our approved patterns. Don't approve it.

Approved patterns, with their "doesn't fit when" lines: [paste]
Feature description: users, data sent to the model, provider and region, actions it can take, what users are told, logs: [paste]

Give:
1. the closest pattern;
2. a line-by-line table: pattern line, what the feature does, FITS, DOESN'T FIT or NOT STATED;
3. the route: checklist review if every line fits, full review if any doesn't;
4. questions to answer before review;
5. the smallest change that would make it fit, if there is one.

Rules:
- NOT STATED sends it back to the feature owner. It doesn't count as a fit.
```

### Checklist

- [ ] Privacy, security, and legal each signed the pattern, with a date
- [ ] "Doesn't fit when" lines written before the first request
- [ ] Feature checked line by line against the pattern
- [ ] Written sign-off before launch, as a milestone on the plan
- [ ] Pattern reviewed when a law or a provider's terms change
- [ ] Share of features that fit a pattern reported each quarter

## Play 10.5: Track each AI feature's regulatory obligations as dated milestones in the program.

**When:** at program start, then every quarter

**Who:** PMO lead, with legal

**Use with:** [Go/no-go scorecard](../release/launch-readiness-and-go-no-go-scorecard.md) · [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md) · [AI release checklist](../release/ai-release-checklist.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

**Skill:** [`tpm-10-5-obligation-watch`](../skills/tpm-10-5-obligation-watch/SKILL.md)

### Prompt

```text
Draft questions for legal about this AI feature, and milestones for the answers. You aren't giving legal advice, and you must not say whether a law applies.

Feature: what it does, who uses it, countries, data, decisions it affects, launch date: [paste]
Obligations register from earlier features: [paste]
Official texts we've saved, with links: [paste]

Give:
1. up to ten questions for legal, each naming the text and article it comes from;
2. a milestone row for each: obligation, question, needed by, owner, evidence that would show it's met;
3. changes to the feature that should trigger asking again, such as a new country, a new use or a decision about a person;
4. dates in the saved texts that fall in the next 18 months.

Rules:
- Use only the pasted texts. If I name a law and haven't pasted it, write TEXT NEEDED.
- Mark every date with its source and the day we read it.
- If I haven't given an owner or a needed-by date, write ASK. An owner in the register is for that earlier feature, so don't carry the name over.
```

### Checklist

- [ ] Legal answered for each market, by name and in writing
- [ ] Each obligation is a milestone with an owner, a date, and evidence
- [ ] Questions with no answer show on the weekly status
- [ ] Official source checked this quarter, with the date
- [ ] Change of use, market, or data triggers a new question
- [ ] Evidence goes into the go/no-go bundle

## Play 10.6: Replay one past release for an auditor in an hour.

**When:** every quarter, on a release older than 90 days

**Who:** release manager

**Skill:** [`tpm-10-6-release-replay`](../skills/tpm-10-6-release-replay/SKILL.md)

### Prompt

```text
Answer these ten questions about release [number] from the audit store records I've pasted. You're helping someone who didn't work on it.

Questions: [paste the ten]
Records, each with its link: [paste]

For each question give: the answer in one sentence, the exact line it came from, the link, and how sure the record makes us (SHOWN, PARTLY, NOT SHOWN).

Rules:
- Never answer from how releases usually work.
- If two records disagree, show both.
- For NOT SHOWN, name the record the pipeline should have kept.
```

### Checklist

- [ ] Release picked at random, older than 90 days
- [ ] Person answering didn't work on it and called nobody
- [ ] Every answer has a link that opens
- [ ] Minutes written down for each question
- [ ] Failures turned into pipeline changes with owners
- [ ] Last round's failures tested again
