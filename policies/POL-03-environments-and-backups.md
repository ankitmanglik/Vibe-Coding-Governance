# POL-03 Environments, backups, and destructive actions

**Purpose:** Keep a way to recover and check that it works before you need it.

**Plain-English background:**
- **Git** is an "undo history" for your whole project. Each save point is called a *commit*.
- **Development (dev)** is a practice copy where mistakes are fine. **Production (prod)** is the real thing that real people use.
- A **destructive action** is anything that deletes, overwrites, or resets data or files.

Some of the [accounts of lost work](../incidents/TRACEABILITY.md) end in recovery. Others end with somebody starting again. Find out which copies you could actually use.

## EB-1 Git from minute one

- Every project above Tier 0 uses Git (or the platform's equivalent version history) from the first session. *(VC-02, VC-14)*
- Make a save point (commit) **before** asking the AI for any change, and after each change that works.
- Push to a remote copy (for example, a private GitHub repo) at least daily, so a wiped laptop is not a lost project.

## EB-2 AI works only in a development copy

- AI tools work only on the [isolated practice copy](../guides/practice-copy.md). Use invented data and separate credentials. No live files, real messages or payments.
- Production data must not be reachable from the AI's environment: no production connection strings, no production keys ([AS-2](POL-02-access-and-secrets.md)).
- Development, staging, and production each have their own credentials and databases. *(E-45)*
- Database changes (migrations) are tried first on a staging copy with realistic data, never for the first time on production. *(E-12)*
- Changes reach production only through a reviewed release ([RT-2](POL-01-risk-tiers-and-roles.md)).

## EB-3 Backups stored separately, and tested

- Backups must live **somewhere the production key cannot delete**: a different account, project, or storage location. *(VC-08)*
- Back up database records **and** uploaded files; they usually live in different places and need separate backups. *(E-37)*
- Test a restore at least once per quarter for Tier 2 and 3, into an isolated environment, and check that both the data and the files are really there. A backup you have never restored is a hope, not a backup. *(E-38)*
- Turn on the platform's point-in-time recovery or deletion protection where offered. *(VC-07)*

## EB-4 A human confirms every destructive action

- The AI must ask, and a person must say yes, before: deleting or moving files in bulk, deleting databases or tables, resetting Git history, force-pushing, running infrastructure teardown commands, or sending messages in bulk. *(VC-01, VC-07, VC-08, VC-09, VC-10, VC-14)*
- Confirmations must show **exactly what will be affected**, not just "OK to proceed?".
- The optional [guardrail settings and hook](../guardrails/) need separate assessment and testing before use. Keep the human approval step.

## EB-5 A code freeze means the AI has no write access

- During a freeze, stop the agent or remove every route it can use to change the affected work. Check file permissions, connected accounts, jobs and keys. A read-only key limits only the actions taken with that key. A chat instruction leaves existing access in place. *(VC-01)*

## EB-6 Infrastructure is for technical owners

- Commands that create or destroy cloud infrastructure (for example `terraform apply/destroy`, `kubectl delete`, cloud CLI delete commands) are run only by the engineering owner, after reading the plan of what will change. *(VC-07)*

## EB-7 Know when it breaks, and how to go back (Tier 2 and 3)

- Set up error tracking and availability checks. Record the name and time when the test alert reaches the person on duty. *(E-49)*
- Rehearse carrying on without the app at [first launch](../guides/first-launch.md). On an update, rehearse going back to the earlier release. Check the records, files, settings and work in progress. Record the date and successful result. *(E-50)*
