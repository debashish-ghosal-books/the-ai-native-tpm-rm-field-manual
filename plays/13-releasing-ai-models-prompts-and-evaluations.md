# Chapter 13: Releasing AI: Models, Prompts, and Evaluations

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 13.1: Version prompts, models, and retrieval settings as release artifacts.

**When:** at every change to the feature's AI configuration

**Who:** feature's team, at the release manager's request

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

### Prompt

```text
Find AI settings that live outside version control.

Our configuration file format: [paste]
Files and code where the feature calls a model: [paste]
Export or copy of settings from the provider's console and admin screens: [paste]

Give:
1. each prompt, model name, setting and index the feature uses, and where it's set today;
2. settings found in more than one place, with both values;
3. model names that aren't an exact version;
4. prompts built in code from pieces, with the file and line;
5. one configuration file that would replace them all.

Rules:
- Copy prompts exactly. Don't improve them.
- A default the code relies on counts as a setting. List it.
- In the single file, where two places disagree or nothing sets a value, write CHOOSE with the values found. Don't pick one.
```

### Checklist

- [ ] Prompt, exact model, settings, and index in one file per feature
- [ ] Nobody can edit a live prompt in a console
- [ ] Version number and the model that answered in every answer's log line
- [ ] Index version recorded, so you know what the feature could read
- [ ] Change goes through a pull request and the pipeline
- [ ] Previous version restored once as a test

## Play 13.2: Gate every prompt or model change on an evaluation set, the way you gate code.

**When:** at every change to the feature's AI configuration

**Who:** release manager, with the feature's team

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-13-2-evaluation-gate`](../skills/tpm-13-2-evaluation-gate/SKILL.md)

### Prompt

```text
Compare a candidate with the live version, case by case. The results are already scored.

Per case: ID, category, live result over three runs, candidate result over three runs, both answers where they differ: [paste]
Threshold per category: [paste]

Give:
1. per category: cases, live passes, candidate passes, threshold, pass or fail;
2. cases that got worse and cases that got better, by category;
3. for each category, worse minus better, and 2 times the square root of (worse plus better), with the sum shown;
4. BLOCK if any category with 50 cases or more is under its threshold, any must-refuse case failed, or worse minus better is over the limit. Otherwise PASS;
5. what the worse cases have in common, with IDs;
6. cases that changed result between runs of the same version.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas, leave the results blank, and start with NOT DECIDED: run the formulas first. One exception: if a must-refuse case failed at least two of its three runs, start with BLOCK and its ID, because that needs no sum.
- Use the majority of three runs as the result.
- In a category with fewer than 50 cases, don't block on the threshold. List every changed answer for two people to read.
- Don't report an overall average.
```

### Checklist

- [ ] Cases come from real requests, with personal data removed
- [ ] Common, hard, past failures, and must-refuse cases all present
- [ ] Each case run three times
- [ ] Compared case by case with the live version, not only by score
- [ ] Threshold per category, and no average used as a gate
- [ ] Scoring model checked against people on a sample
- [ ] 100 recent questions the team hasn't seen scored each month and before each go/no-go
- [ ] Set reviewed monthly, with new failures added

## Play 13.3: Run a new model or prompt in shadow on live requests before any user sees its answers.

**When:** before switching a feature to a new model or a rewritten prompt

**Who:** feature's team, at the release manager's request

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-13-3-shadow-diff`](../skills/tpm-13-3-shadow-diff/SKILL.md)

### Prompt

```text
Group the differences between two versions' answers to the same live questions.

Pairs where the answers differ: question, live answer, new answer, source text each one had, personal data removed: [paste]
Total conversations compared: [number]

Give:
1. groups: same facts in other words, shorter or longer, format change, different refusal, different fact, with counts and three IDs each;
2. for "different fact," which answer the source supports, with the quoted line, or NEITHER;
3. changes in format that could break a customer's tool;
4. new evaluation cases, one per group that matters;
5. the 5 pairs a person should read first.

Rules:
- The counts must add up to the pairs pasted.
- Don't say which version is better overall. The feature owner decides per group.
- Don't judge a fact without the source.
```

### Checklist

- [ ] Nothing the shadow version does reaches a customer or changes data
- [ ] Sample sized to a budget agreed first
- [ ] Answers stored under the same rules as live logs
- [ ] Refusals, length, speed, and cost compared as well as facts
- [ ] Every group decided by the feature owner
- [ ] New cases added to the evaluation set before the switch

### Prompt: Rewritten Service

```text
Group the differences between an old service and its rewrite.

Differing pairs: request, old response, new response, with personal data removed: [paste]
Total requests compared: [number]
What the rewrite was supposed to change on purpose: [paste]

Give:
1. groups by cause, with the count, share of all requests, and three examples each;
2. for each: INTENDED, HARMLESS FORMAT CHANGE, BREAKS A CONSUMER or WRONG RESULT;
3. what in the old code explains it, if I pasted the code;
4. pairs you couldn't explain, by ID;
5. test cases to add, one per group.

Rules:
- The counts must add up to the number of differing pairs.
- Put any wrong result first, however rare.
- A person decides what's a fix. Don't write "safe to switch."
```

### Checklist: Rewritten Service

- [ ] Writes, payments, emails, and calls to others switched off in the copy
- [ ] Enough traffic to include month-end or other unusual cases
- [ ] Every group of differences has a person's decision
- [ ] Nothing left unexplained
- [ ] Each group added as a test
- [ ] Old version kept running, ready to switch back
- [ ] Switched over in stages

## Play 13.4: Pin the model version, keep a tested fallback, and plan the move before the provider retires it.

**When:** monthly check, and on the day a provider announces a retirement

**Who:** release manager, with the feature's team

**Schedule:** yes, once it has worked by hand

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-13-4-model-retirement-watch`](../skills/tpm-13-4-model-retirement-watch/SKILL.md)

### Prompt

```text
Plan our move off a model the provider is retiring.

Provider's notice, pasted in full: [paste]
Features that use the model, with owner, evaluation scores and customer notice period: [paste]
Successor and fallback scores we have: [paste]
Holidays, freezes and release dates until the end date: [paste]
Working days each step takes us, from the evaluation to the last day of the rollout: [paste]
Who decides on a freeze exception, and on using the fallback: [paste]

Give:
1. the last day the model works, quoted from the notice, and the days left;
2. a plan per feature, worked backward: rollout, customer notice with the results in it, fixing what the shadow run finds and rerunning the gate, shadow run, prompt changes, evaluation;
3. spare days per feature, smallest first;
4. features where the fallback could serve while we finish, and what they'd lose;
5. the decision needed this week, and who makes it.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- Count working days. Leave out freezes, unless the owner has approved the move as an exception.
- If the spare days are negative, say so in the first line.
- Don't assume the successor works with today's prompt.
- If I haven't given a step's length, a notice period or who decides, write ASK. Don't suggest one.
```

### Checklist

- [ ] Build fails on any model name that isn't an exact version
- [ ] Fallback has current scores, from a second provider where possible
- [ ] Switch tested in staging this quarter, with the time it took
- [ ] Retirement date or notice period recorded for every model
- [ ] Provider's page read this month
- [ ] Successor evaluated in the week it appears
- [ ] Customer notice goes out after the shadow run, so it carries the results
- [ ] Move finishes at least two weeks before the end date

## Play 13.5: Watch production behavior for drift between releases.

**When:** daily by machine, weekly by a person

**Who:** release manager, with the feature's team

**Schedule:** yes, once it has worked by hand

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-13-5-drift-watch`](../skills/tpm-13-5-drift-watch/SKILL.md)

### Prompt

```text
Find what's behind this change in an AI feature's answers. No release happened in the period.

Weekly scores, refusals, length and ratings, with sample sizes: [paste]
Thirty low-scoring answers with the question and the documents each used: [paste]
Other changes in the period: documents added or removed, provider notices, traffic by type of question: [paste]

Give:
1. which measures moved more than the sample size can explain;
2. the date the change began;
3. what the low-scoring answers share: the same document, topic, length, language or customer type, with counts;
4. the likely cause, with the evidence, or CAUSE NOT SHOWN;
5. one test that would confirm it;
6. cases to add to the evaluation set.

Rules:
- Check new questions from users separately from worse answers to old questions.
- Don't blame the provider without a notice or a date that matches.
```

### Checklist

- [ ] Live sample scored daily with the release rubric, with personal data removed
- [ ] Seven-day averages charted, with a limit for each
- [ ] Refusals, length, and requests for a person tracked too
- [ ] Document changes and provider notices on the same chart
- [ ] Owner reads the worst answers every week
- [ ] Worst cases added to the evaluation set monthly

## Play 13.6: Put token and cost circuit breakers on AI features.

**When:** before launch, then each month against real use

**Who:** feature's team, at the release manager's request

**Use with:** [Cost worksheet](../program/ci-and-ai-cost-worksheet.md) · [AI release checklist](../release/ai-release-checklist.md)

### Prompt

```text
Propose cost limits for this AI feature from its real use.

Cost per conversation and per answer, average and highest 1%: [paste]
Use per customer and per account per day, average and highest 1%: [paste]
Expected daily cost and the most the owner would accept: [paste]

Give a table: limit (answer, conversation, customer, account, whole feature), value, how many real users would have hit it last month, and what they'd see.
Then list:
1. accounts that would hit a limit in normal work, so we can talk to them first;
2. the alert level below each limit, and who gets it;
3. how to test each limit before launch;
4. ways to run up cost that no limit here covers, such as retries or very long documents.

Rules:
- A limit that would stop more than 1 in 100 normal users is too low.
- Every limit needs words the customer will see.
```

### Checklist

- [ ] Limits on answer, conversation, customer, account, and whole feature
- [ ] Enforced in our own service, so they hold for every provider
- [ ] Retries and agent loops count toward the limits
- [ ] Customer sees a clear message and a way forward
- [ ] Owner and finance alerted before the limit, not at it
- [ ] Every limit tested before launch
- [ ] Accounts near a limit contacted

## Play 13.7: Choose the model on your own evaluation set, its cost, and its terms.

**When:** at program start, then every six months

**Who:** TPM, with the product owner and the feature's team

**Use with:** [AI release checklist](../release/ai-release-checklist.md)

**Skill:** [`tpm-13-7-model-choice`](../skills/tpm-13-7-model-choice/SKILL.md)

### Prompt

```text
Build a comparison of models for one feature from our own test results. Don't use what you know about these models or any public ranking.

Threshold per category, cost limit and speed limit: [paste]
Per model: results by category with counts, tokens sent and returned, price, time for the slowest 1 in 20: [paste]
Contract terms per provider: region, training, retention, retirement notice, price changes: [paste]

Give:
1. a table with every model and every limit, marked pass or fail;
2. cost per conversation and per month at [number] conversations, with the sum;
3. the cheapest model that passes everything;
4. the best fallback from another provider, and what it fails;
5. pairs of models whose scores are too close to separate with this many cases;
6. a decision record: choice, reasons, what we gave up, date to look again.

Rules:
- Work out every number with code or a spreadsheet formula, and show it. If you can't run code here, give me the formulas and leave the results blank.
- A model that fails one category fails. Don't average.
- If no model passes, say so, and name the closest with its gaps.
```

### Checklist

- [ ] Terms checked before any testing
- [ ] Three to five models, at least two providers, different sizes
- [ ] Same cases, and the same time spent on each model's prompt
- [ ] Scorers didn't know which model wrote which answer
- [ ] Cost computed from our own token counts
- [ ] Fallback chosen at the same time
- [ ] Decision signed, with a date to look again
