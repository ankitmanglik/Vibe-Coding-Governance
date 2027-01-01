# Reports, studies and the checks they suggest

There are **29 distinct entries** in the [source register](incidents.csv). VC-13 was a second report of VC-08. VC-31 was a forum directory and is excluded. The original numbers still work with the handbook.

The categories distinguish research, company statements, personal accounts and discussion. The links support the attributed accounts. They cannot establish every cause or loss. In particular, VC-11’s costs do not reconcile. The controls below are our recommendations.

## Themes

| Theme | Subject | Entries |
|---|---|---|
| T1 | Destructive actions and recovery | VC-01, VC-02, VC-07, VC-08, VC-09, VC-10, VC-14 |
| T2 | Keys and permissions | VC-05, VC-08, VC-15, VC-20, VC-21, VC-22 |
| T3 | Login and data access | VC-03, VC-04, VC-15, VC-16, VC-17, VC-18, VC-19, VC-20, VC-21, VC-22, VC-23, VC-28 |
| T4 | Runaway loops and costs | VC-11, VC-20, VC-28 |
| T5 | Unreviewed changes and AI over-confidence | VC-01, VC-05, VC-06, VC-10, VC-12, VC-28, VC-29, VC-30 |
| T6 | Platform dependence | VC-17, VC-19, VC-23, VC-24, VC-25, VC-26, VC-27 |

## Incident → controls

| ID | Account | Relevant controls |
|---|---|---|
| VC-01 | The database that came back | EB-2, EB-4, EB-5, VO-2 |
| VC-02 | The login went. So did the app | EB-1, VO-1 |
| VC-03 | All you needed was the link | SR-1, PL-1, PL-2 |
| VC-04 | Fifteen apps, all from the same three briefs | SR-1, SR-4 |
| VC-05 | Who agreed to put it live? | AS-1, VO-1, VO-6 |
| VC-06 | It kept undoing the good bits | VO-1, VO-5, PL-3 |
| VC-07 | A course website disappears | EB-2, EB-3, EB-4, EB-6 |
| VC-08 | Nine seconds and a very long weekend | AS-2, AS-3, EB-2, EB-3, EB-4 |
| VC-09 | A clean-up that reached the whole drive | RT-3, EB-4 |
| VC-10 | The orders to stop came by phone | RT-3, EB-4, CL-4, VO-4 |
| VC-11 | Eleven days of conversation | AS-5, CL-1, CL-2 |
| VC-12 | The old instruction | AS-2, RT-2, VO-1 |
| VC-14 | A folder that wasn’t there | EB-1, EB-4 |
| VC-15 | A key in plain sight at Moltbook | AS-1, AS-3, AS-4, SR-2 |
| VC-16 | The check that worked backwards | SR-1, SR-3 |
| VC-17 | What did “public” mean? | RT-5, SR-3, SR-6, PL-1 |
| VC-18 | Who sets the rules on a database? | SR-2 |
| VC-19 | A private app that let strangers join | SR-4, PL-1, PL-2 |
| VC-20 | The paywall at EnrichLead | AS-1, AS-5, SR-5 |
| VC-21 | Look at the size of the sample | AS-1, AS-3, SR-1, SR-2 |
| VC-22 | An internal app on the open internet | AS-1, AS-4, SR-4 |
| VC-23 | A reporter lends a hand | SR-1, PL-1 |
| VC-24 | A blank permission window | PL-4 |
| VC-25 | The message that wouldn’t go away | PL-4, PL-6 |
| VC-26 | The script was still running | RT-5, PL-3, PL-5 |
| VC-27 | It worked yesterday | PL-4 |
| VC-28 | One welcome email would have done | CL-2, CL-3, SR-3, VO-2 |
| VC-29 | Describe what should happen | VO-3, VO-5 |
| VC-30 | Who’s doing the demo? | VO-2 |

## Control → incidents

| Control | Short name | Entries or launch checks |
|---|---|---|
| RT-2 | Reviewer required by risk tier | VC-12 |
| RT-3 | Automatic approval off at every tier. List any specific low-risk exceptions. Always ask before destructive actions. | VC-09, VC-10 |
| RT-5 | Keep a register of every project | VC-17, VC-26 |
| AS-1 | Never paste secrets into chat or code | VC-05, VC-15, VC-20, VC-21, VC-22 |
| AS-2 | Least-privilege, no production tokens for AI | VC-08, VC-12 |
| AS-3 | No secrets in the repository, scan before push | VC-08, VC-15, VC-21 |
| AS-4 | Browser keys are public | VC-15, VC-22 |
| AS-5 | Spending limits on every key | VC-11, VC-20 |
| EB-1 | Git from minute one, checkpoint before changes | VC-02, VC-14 |
| EB-2 | AI works only in a development copy | VC-01, VC-07, VC-08 |
| EB-3 | Backups stored separately and tested | VC-07, VC-08 |
| EB-4 | A human confirms destructive commands | VC-01, VC-07, VC-08, VC-09, VC-10, VC-14 |
| EB-5 | Code freeze means no AI write access | VC-01 |
| EB-6 | Infrastructure changes only by a technical owner | VC-07 |
| EB-7 | Monitoring and rehearsed rollback | Pre-launch checklist (E-49, E-50) |
| SR-1 | Security check before sharing or launch | VC-03, VC-04, VC-16, VC-21, VC-23 |
| SR-2 | Every table has per-user access rules | VC-15, VC-18, VC-21 |
| SR-3 | Test as a stranger and as another user | VC-16, VC-17, VC-28 |
| SR-4 | Server-side login checks and CSRF protection | VC-04, VC-19, VC-22 |
| SR-5 | Payment checks enforced on the server | VC-20 |
| SR-6 | Re-check old projects after platform fixes | VC-17 |
| SR-7 | Feature checks match what the app does | Pre-launch checklist ([Checklist E](../checklists/E-launch-checks-by-feature.md)) |
| SR-8 | Treat everything users send as untrusted | Pre-launch checklist (E-7, 20–23) |
| SR-9 | Payment messages are verified | VC-20; pre-launch checklist (E-29–32) |
| SR-10 | AI features act as the user | Pre-launch checklist (E-25) |
| SR-11 | Personal data private in files, caches, logs | Pre-launch checklist (E-33–36) |
| CL-1 | Hard budget caps and alerts | VC-11 |
| CL-2 | Limits and kill switch on automations | VC-11, VC-28 |
| CL-3 | Sending caps and test mode for email | VC-28 |
| CL-4 | A stop button that really works | VC-10 |
| CL-5 | Per-user limits on anything that costs money | VC-11; pre-launch checklist (E-26) |
| CL-6 | Timeouts and limited retries on outside calls | VC-11; pre-launch checklist (E-28) |
| VO-1 | Small changes, one at a time | VC-02, VC-05, VC-06, VC-12 |
| VO-2 | Verify the AI's claims yourself | VC-01, VC-28, VC-30 |
| VO-3 | Describe and test the expected behaviour | VC-29 |
| VO-4 | Keep rules in a project file, restart long sessions | VC-10 |
| VO-5 | Know when to bring in an engineer | VC-06, VC-29 |
| VO-6 | Check packages before installing | VC-05 |
| PL-1 | Approved platforms list | VC-03, VC-17, VC-19, VC-23 |
| PL-2 | Don't assume platform defaults are secure | VC-03, VC-19 |
| PL-3 | Keep an exit route (code in Git) | VC-06, VC-26 |
| PL-4 | Check platform status before debugging | VC-24, VC-25, VC-27 |
| PL-5 | Record where things live and who owns them | VC-26 |
| PL-6 | Admin allowlist for third-party app permissions | VC-25 |

Feature checks refer to [Checklist E](../checklists/E-launch-checks-by-feature.md), adapted from the community launch checklist. RT-1 (classification) and RT-4 (training) apply across the register. See the [policies](../policies/).
