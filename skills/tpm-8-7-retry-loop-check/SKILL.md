---
name: tpm-8-7-retry-loop-check
description: Finds agent retry loops in CI run history, counts reruns and runner minutes per merged change by author type, flags changes over the retry cap and likely flaky jobs, and prices the loops (Play 8.7 of The AI-Native Technical Program Manager's Field Manual). Use every week.
---

# Retry Loop Check (Play 8.7)

Find the changes where an agent kept rerunning a failing build. Don't change the cap or quarantine tests. The release manager and the platform team decide those.

## Inputs

- A week of CI run history: change ID, author type, job, commit, result, runner type, minutes.
- The retry cap for agent identities, three consecutive failures on the same job by default (a starting point).
- The price per runner minute, by runner type.

## Steps

1. With code or a spreadsheet formula, compute reruns per change, failed runs per merged change, and runner minutes per merged change, for agents and for people. If you can't run code, give the formulas and leave the results blank.
2. List changes over the cap, with the job and the number of runs.
3. List jobs that both failed and passed on the same commit, as likely flaky, for quarantine with an owner and a fix date.
4. For the three changes with the most reruns, report what the agent changed between runs, if the data shows it. Report code fixes apart from runs repeated on the same code.
5. Price the loops by runner type, since Mac and GPU runners cost the most per minute.

## Output

The per-change measures by author type, the changes over the cap, the likely flaky jobs, the three worst changes, and the cost.

## Limits

- Don't name a cause without the log line that shows it.
- A change with many reruns often points to missing context in the agent's instructions or a test that needs fixing. Say which one the data supports, or write NOT KNOWN.
