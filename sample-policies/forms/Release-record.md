# Release record

Use one record for one version. A change needs a new decision. Use [Checklist C](../../checklists/C-before-you-share.md) and [the reviewer’s checks](../../procedures/PRO-02-pre-launch-security-check.md). Keep private evidence in an approved place. Record its location here without including passwords or personal data.

| Item | Record |
|---|---|
| Project, proposed version and date | |
| Tier and reasons | |
| Builder and contact | |
| Practice copy, accounts, new connections and evidence of isolation | |
| Tests, actual results and dated evidence | |
| Enabled automatic jobs, count and time limits, tested stop and alert, or reason excluded | |
| Messages, daily limits per recipient and overall, delayed reply result, or reason excluded | |
| Failed or unanswered items, person responsible and next check date for each | |
| Items that do not apply and the reason for each | |
| Separate restore of records and sample files, date and result | |
| Tier 2 and 3. Technical reviewer, decision, signature and date | |
| Recovery rehearsal, date and outcome. First launch — carry on without the app. Update — return to the previous version. Account for records, files and settings. | |
| Name of the person who received the test alert and when | |
| Tier 3. Engineering owner, approval for this version, signature and date | |
| Authorised person who verified live settings, date and evidence, where applicable | |
| Final decision, date and next project review within six months | |

## Open items and follow-up

Keep earlier decisions. Add a row whenever a result changes. If the version changes, use a new record.

| Item | Result or evidence location | Who will act | Check again on | Verified by and date |
|---|---|---|---|---|
| | | | | |

A reviewer can sign a report that says **Hold**. The reviewer confirms each applicable pass for this version before the engineering owner decides on a Tier 3 release. See the [completed example](Release-example.md) and the [first-launch rehearsal](../../guides/first-launch.md).

**Hold** if a required check failed, a result is missing or an approval is outstanding. Explain every N/A. Tier 0 stays private. A Tier 1 builder completes the relevant checks and registers the project. Tiers 2 and 3 require a signed technical review, working alerts and a successful rehearsal. At Tier 3 the engineering owner must also approve the release and take charge of it.

## What does a signature tell me?

A booking form collected names. It now takes deposits. The reviewer has signed, but nobody has rehearsed going back and the engineer has not approved this version. **Tier 3. Hold.** The booking form was Tier 2 before the deposits. The signed review alone cannot release this version.
