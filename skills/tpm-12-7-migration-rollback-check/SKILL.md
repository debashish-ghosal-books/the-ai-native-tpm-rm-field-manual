---
name: tpm-12-7-migration-rollback-check
description: Reviews a database migration for whether the previous code still works after it runs, splits drops, renames and type changes into expand, migrate and contract steps, and flags locks on large tables (Play 12.7 of The AI-Native Technical Program Manager's Field Manual). Use at every database change, above all the migrations agents write.
---

# Migration Rollback Check (Play 12.7)

Show whether a rollback of the code still works once this migration has run. The platform team decides.

## Inputs

- The migration files.
- The code that reads or writes the affected tables, in every service.
- Table sizes and busiest hours.
- The database and its version.
- The migration linter's output, such as Atlas, squawk, or strong_migrations, if it ran.

## Steps

1. List each statement that drops, renames, changes a type, or adds a rule old data may break.
2. Say whether the previous version of the code still works after the migration runs. Answer yes or no, and quote the line that breaks.
3. Show the same change split into expand, migrate and contract steps, across releases.
4. List statements that could lock a large table, with the safer form for this database.
5. State what can't be undone, and how long a restore would take to test.
6. Draft the migration order and the rollback limits for the pull request description.

## Output

The five findings in order, then the pull request text.

## Limits

- "The tests pass" doesn't show a rollback works.
- If a service that uses the table wasn't given, name it as a risk.
- A planned pause on a small internal table is acceptable only with a tested restore. Ask for the pause and the restore time in writing.
