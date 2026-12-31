# Chapter 14: Web, API, and Legacy Releases

The prompts and checklists for this chapter of *The AI-Native Technical Program Manager's Field Manual*. Text in square brackets is yours to fill in. Take out secrets and personal data before you paste anything. [All plays](README.md)

## Play 14.1: Check every public API change against the published specification, and keep breaking changes out of a released version.

**When:** at every pull request that touches a public API

**Who:** platform team, at the release manager's request

**Use with:** [Dependency contract template](../program/dependency-contract-template.md) · [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Explain this API specification change to the people who call the API.

Output of the comparison tool: [paste]
Old and new specification for the affected parts: [paste]
Which customers or services call them, if known: [paste]

Give:
1. each change as BREAKING, SAFE, or CHECK (a caller might depend on it);
2. what a caller would see if we shipped it today, with an example request and response;
3. for each breaking one, how to add it without breaking: new field, new version or a default;
4. a changelog entry a developer outside our company would understand;
5. changes in meaning the tool can't see, such as a date that's now in another time zone.

Rules:
- Tighter limits, new required inputs and new values in a fixed list are BREAKING or CHECK, never SAFE.
- Don't suggest that callers will cope.
```

### Checklist

- [ ] Specification built from the code on every change
- [ ] Compared with the published version, not with last week's build
- [ ] Build fails on a breaking change in a released version
- [ ] API owner approved every specification change
- [ ] Changelog entry edited by a person
- [ ] Rule written in the agent instruction file

## Play 14.2: Treat AI-generated fields in API responses as part of the contract.

**When:** before an AI field goes into an API response, then at each model or prompt change

**Who:** API team, at the TPM's request

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

### Prompt

```text
Write the contract for the AI-generated fields in this API response.

Fields, with what they're for and who reads them: [paste]
Thirty real outputs from the current model: [paste]
Limits on the caller's side, such as column lengths: [paste]

Give:
1. a JSON schema: types, allowed values, longest length, required or optional;
2. outputs in my sample that would fail it, with the reason;
3. the fallback response when an output fails, which must pass the schema too;
4. evaluation cases that try to break the structure: very long input, another language, empty input, a request for a different format;
5. which later changes to this schema would be breaking.

Rules:
- Use a fixed list wherever a caller will branch on the value.
- Don't loosen the schema to fit a bad sample. Report it.
```

### Checklist

- [ ] Types, allowed values, and longest lengths published
- [ ] Every response checked before it's returned
- [ ] Fallback defined, tested, and documented for callers
- [ ] Fallbacks counted and watched as an output-quality signal during rollout
- [ ] Structure checks included in the evaluation set
- [ ] Configuration version returned with each response
- [ ] Failed checks counted and alerted

## Play 14.3: Release tool definitions that customers' AI agents call as API changes, and test them with agents.

**When:** at every change to a tool other people's agents call

**Who:** API team, at the release manager's request

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-14-3-tool-definition-test`](../skills/tpm-14-3-tool-definition-test/SKILL.md)

### Prompt

```text
Write test tasks for tools that customers' AI agents will call.

Current tool definitions: name, description, input schema: [paste]
Proposed definitions: [paste]
Common things customers ask for: [paste]

Give:
1. 20 tasks in a customer's words, each with the right tool and inputs, or NO TOOL when none fits;
2. five tasks where two tools look right, and how to tell;
3. words in the proposed descriptions that could change which tool is chosen;
4. changes that break a saved call: removed tool, renamed or newly required input;
5. what a retrying agent could do twice, and the input that would prevent it.

Rules:
- Write tasks the way people talk. Don't reuse words from the descriptions.
- Include tasks the tools should refuse.
```

### Checklist

- [ ] Tool names, descriptions, and inputs kept in version control
- [ ] Wording changes tested with agents, not only checked against a schema
- [ ] Test tasks run on at least two agent products customers use, in a test environment
- [ ] Removed tools and renamed inputs treated as breaking
- [ ] Calls that change data take a key that stops duplicates
- [ ] Agent traffic has its own limits and its own line on the dashboard

## Play 14.4: Roll out by region, and check AI model availability and data residency in each region before the rollout reaches it.

**When:** before a rollout enters each region

**Who:** release manager, with the platform team

**Use with:** [Compliance intake matrix](../policy/privacy-security-and-ai-compliance-intake-matrix.md) · [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

### Prompt

```text
Check whether this AI feature may roll out to the next region.

Region table for the feature: [paste]
Provider's page on models and limits per region: [paste]
Contract and legal rules on where data may go: [paste]
Expected peak use in the region: [paste]

Give, per item: what's needed, what the documents show with a quote, and READY, NOT READY or NOT STATED.
Cover: exact model version, where requests are processed, data allowed there, limit against peak, fallback in region, language, notice to customers.
Then give GO or STOP, and the shortest list of actions to reach GO.

Rules:
- NOT STATED means STOP.
- "Available in Europe" doesn't say where data is processed. Ask.
```

### Checklist

- [ ] Exact model version available in the region
- [ ] Processing location written in the contract, not assumed
- [ ] Data classes approved for that location
- [ ] Limit covers the region's expected peak
- [ ] Fallback tested in the region, under the same data rules
- [ ] Pipeline reads the table and stops on a gap unless the AI feature's switch is off in that region

## Play 14.5: Split changes that span several services into steps that each deploy alone.

**When:** each time one change touches more than one service

**Who:** TPM, with the service teams

**Use with:** [sdlc-squad setup](../ai-setups/sdlc-squad-setups-by-play.md)

### Prompt

```text
Plan the deploy order for a change that spans services.

Pull requests with service, files and descriptions: [paste]
Which service calls which, and which events each sends or reads: [paste]

Give:
1. the steps in order, each one deployable alone, with the reason it comes there;
2. after each step, whether every service still works with its neighbors' old version;
3. the flag that turns the behavior on, and when;
4. the undo order;
5. steps that can't be made safe alone, and how to split them further.

Rules:
- Adding: the provider first. Removing: every user first, provider last.
- Events: readers first, senders after.
- If any step needs two services deployed together, stop and say so.
```

### Checklist

- [ ] Linked changes across services spotted automatically
- [ ] Order written down, with the reason
- [ ] Each step works with its neighbors' old version
- [ ] New behavior behind a flag that turns on last
- [ ] Undo order written and shorter than five steps
- [ ] Removal comes in a later release

## Play 14.6: Put a modern release path in front of a system that releases quarterly.

**When:** at program start, then at each quarterly release of the core system

**Who:** TPM, with the core system's owner

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

### Prompt

```text
Sort what our program needs from a core system that releases quarterly.

List of needs, one per line: [paste]
Interfaces the core system offers today: API, file, queue, screen: [paste]
Its release dates, freeze dates and test windows: [paste]
Contract terms on copying data, if it's a vendor's product: [paste]

For each need give: READ, WRITE or RULE CHANGE; what could serve it without a core release; how old the data would be and whether that's acceptable for the use; and what's left for the core system.
Then give:
1. needs that can ship before the next quarterly date;
2. needs that must wait, with the last date to submit the change;
3. the manual step that covers each gap, its owner and its end date;
4. what breaks if the core system changes its interface.

Rules:
- If a decision depends on fresh data, such as a payment, don't serve it from a copy.
- If I haven't named an owner for a manual step, write ASK. Don't suggest one.
- Don't propose replacing the core system.
```

### Checklist

- [ ] Needs sorted into reads, writes, and rule changes
- [ ] Copied data shows its age to the customer
- [ ] Writes kept until the core system confirms them
- [ ] New features never call the core system directly
- [ ] Core system's dates, freeze, and test windows on the program calendar
- [ ] One owner for the boundary between the two
- [ ] Cutover runbook written hour by hour, and rehearsed in full three weeks ahead
- [ ] One person decides go or turn back, at a time that leaves room for the restore
- [ ] Agents paused on every system in the runbook until the window closes
- [ ] Manual workarounds have an end date

## Play 14.7: Put enterprise tenants in later rings with a preview window, and let their admins control AI features.

**When:** once to set up, then at every change enterprise customers will notice

**Who:** release manager, with the account teams

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

### Prompt

```text
Propose release rings from our customer list.

Customers: name or ID, size, contract terms on change notice, integrations, support tickets after past releases, whether they asked to be early: [paste]
Our risk tiers and normal rollout: [paste]

Give:
1. three or four rings, with the rule that puts a customer in each;
2. customers the rules place oddly, for a person to decide;
3. preview days per ring and tier, checked against contract notice terms;
4. contracts that require more notice than the ring gives;
5. the AI switch's default per customer, from their contract.

Rules:
- The first outside ring must include customers whose use looks like the later rings, or it proves nothing.
- A customer may move later. Nobody skips a security fix.
```

### Checklist

- [ ] Ring stored per customer, and read by the pipeline
- [ ] Early ring includes customers with integrations
- [ ] Preview long enough for the customer's own approval process
- [ ] Preview shows AI behavior, with the evaluation summary
- [ ] AI switch works per customer, and survives a release
- [ ] Reasons for switching off collected and sent to product

## Play 14.8: Publish an API version and deprecation policy, and run each deprecation as a program.

**When:** once for the policy, then one program per retired version

**Who:** TPM, with the API owner

**Use with:** [Dependency contract template](../program/dependency-contract-template.md)

**Skill:** [`tpm-14-8-deprecation-tracker`](../skills/tpm-14-8-deprecation-tracker/SKILL.md)

### Prompt

```text
Write a migration guide from one API version to the next.

Specification of both versions, or the comparison tool's output: [paste]
Our sample code in the old version: [paste]
End date and policy: [paste]

Give:
1. one page: what ends, when, what to do, how long it takes a typical customer;
2. a table: old call, new call, what changed, example of each;
3. changes in meaning, such as units, time zones or default values;
4. how to test without touching live data;
5. the three mistakes a developer is most likely to make;
6. the short email that goes with it.

Rules:
- Every example must use calls that exist in the specifications I pasted.
- If the new version can't do something the old one did, say so at the top.
- If I haven't given the time a customer needs, write TIME NOT KNOWN.
```

### Checklist

- [ ] Policy published: how long a version lives, and how much notice
- [ ] Deprecation and Sunset headers returned on every call to the old version
- [ ] Use counted per customer, every week
- [ ] Migration changes opened in your own SDKs and samples
- [ ] Largest users contacted by a person
- [ ] End date kept, or moved for everyone with a written reason
- [ ] Product owner signed before the switch-off

## Play 14.9: Mark every deploy, flag change, and AI configuration release on the dashboards, by tenant.

**When:** once to set up, then used at every incident and support question

**Who:** platform team, at the release manager's request

**Use with:** [Rollout and rollback runbook](../release/staged-rollout-and-rollback-runbook.md)

**Skill:** [`tpm-14-9-change-suspects`](../skills/tpm-14-9-change-suspects/SKILL.md)

### Prompt

```text
Rank the changes that could explain this incident. An engineer will confirm before anyone acts.

Incident: what's wrong, who's affected, start time: [paste]
Change events from the 24 hours before it: [paste]
Which services call which: [paste]

Give a table, most likely first: change, minutes before the start, overlap with the affected service, customers and region, why it could cause this, and what would rule it out.
Then list:
1. AI configuration and flag changes separately, since they're easy to miss;
2. kinds of change that may have happened and aren't in the events, such as provider updates or document changes.

Rules:
- Close in time isn't proof. Say what links the change to the symptom.
- If nothing fits, write NO LIKELY CHANGE.
```

### Checklist

- [ ] Deploys, flags, AI configuration, and document changes all send events
- [ ] Each event says which customers and regions it reached
- [ ] Events drawn on the service dashboards
- [ ] Support can see a customer's change history without engineering
- [ ] Provider notices added by hand or by a feed
- [ ] Same events feed the failure rates (Play 12.4)
