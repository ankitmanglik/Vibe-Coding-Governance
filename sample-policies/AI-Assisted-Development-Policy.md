# [COMPANY NAME] AI-Assisted Development ("Vibe Coding") Policy

| | |
|---|---|
| **Policy ID** | [e.g. IS-POL-0XX] |
| **Version** | 1.0 |
| **Owner** | [Role, e.g. Chief Information Security Officer] |
| **Approved by** | [Name, role] |
| **Effective date** | [DD Month YYYY] |
| **Next review** | [12 months after effective date] |
| **Classification** | Internal |

> **Editing note.** Fill in the bracketed choices, names, dates and links. Codes such as [EB-2] refer to controls in the toolkit. Delete this note before issue.

---

## 1. Purpose

[COMPANY NAME] encourages employees to use AI tools to build software, automations, and apps. This policy makes sure that work does not put our data, customers, money, or systems at risk. It sets the minimum rules everyone must follow, scaled to how much harm a project could cause.

## 2. Scope

This policy applies to:

- all employees, contractors, and temporary staff ("**Users**");
- any software, script, automation, spreadsheet code, workflow, or app that is created or changed with the help of an AI tool ("**AI-Assisted Project**"), whether or not the User can read code;
- all AI coding assistants, AI agents, and AI app-building platforms ("**AI Tools**"), whether provided by [COMPANY NAME] or not, when used for [COMPANY NAME] work or with [COMPANY NAME] data.

It does not replace the [Information Security Policy], [Acceptable Use Policy], [Data Protection Policy], or [Change Management Policy]. Where they conflict, the stricter rule applies.

## 3. Definitions

| Term | Meaning |
|---|---|
| **AI Agent** | An AI Tool that can take actions itself, such as running commands, editing files, or calling services. |
| **Secret** | A password, secret key, access token, private key or private connection string. A deliberately public key requires verified access controls. |
| **Production** | Any system, data, or environment used by real customers, employees, or business processes. |
| **Development Environment** | A separate copy for building and testing, containing only test or anonymised data. |
| **Destructive Action** | Any action that deletes, overwrites, moves in bulk, resets, or sends in bulk (files, data, infrastructure, messages). |
| **Technical Reviewer** | A person named by [Engineering / IT] who can assess code and security. |
| **Engineering Owner** | The engineering team or person accountable for a Production system. |
| **Approved Tools List** | The list of AI Tools approved under section 6, maintained by [IT / Security]. |
| **Project Register** | The central record of AI-Assisted Projects described in section 5.3. |

## 4. Roles and responsibilities

| Role | Responsibilities |
|---|---|
| **Users** | Follow this policy and the published checklists; classify projects honestly; report incidents immediately. |
| **Managers** | Make sure their team members complete training; are told about all Tier 1+ projects in their team. |
| **Technical Reviewers** | Complete the pre-launch security check for Tier 2+ projects before release. |
| **Engineering Owners** | Approve every Tier 3 release; own Production access, infrastructure, and backups. |
| **[IT / Security]** | Maintain the Approved Tools List, guardrail configuration, and Project Register; receive incident reports; approve exceptions. |
| **Policy Owner** | Keep this policy current and review it at least annually. |

## 5. Risk tiers and project governance

### 5.1 Classification [RT-1]

Before starting, Users **must** classify every AI-Assisted Project into the highest applicable tier:

| Tier | Description | Minimum requirements |
|---|---|---|
| **0 Sandbox** | Private, isolated experiment with invented data and no higher risks. | Checklist A before starting and B as you work. Reclassify before sharing. |
| **1 Internal** | Ordinary work for one person or one team with none of the higher risks. | Checklists A to C. Register the project and tell your manager. |
| **2 Sensitive** | Private, customer or financial data, logins, messages to others, outside users or public internet access, even without a login. | Tier 1 plus a named technical reviewer before building, signed checks for this version, a successful rehearsal and working alerts. |
| **3 Critical** | Payments, paid access, infrastructure or essential operations that cannot wait. | Tier 2 plus an engineering owner who checks the rehearsal and the named alert recipient and approves every release. |

If unsure, Users **must** choose the higher tier. Users **must** re-classify a project when its use or data changes.

### 5.2 Reviewers [RT-2]

Tier 2 and 3 projects must have a named Technical Reviewer before development. A Tier 3 prototype stays isolated until an Engineering Owner accepts responsibility for release.

### 5.3 Project Register [RT-5]

Every Tier 1+ project **must** be recorded in the Project Register with: name, owner, tier, platform and location, data used, reviewer, and last review date. Projects **must** be reviewed [at least every six months] and whenever their purpose, tier or use changes and retired projects removed or archived.

## 6. Approved AI Tools and platforms [RT-3, PL-1, PL-2, PL-6]

6.1 Users **must** use only AI Tools on the Approved Tools List for [COMPANY NAME] work, within the maximum tier listed for each tool.

6.2 [IT / Security] **must** assess each tool before approval, including: separation of development and Production, backup and recovery, secret storage, access-control defaults, audit logging, data retention and training use, and the vendor's security-fix process.

6.3 Users **must not** assume a platform's default settings are secure.

6.4 Keep automatic approval off at every tier. A reviewer may approve a written list of low-risk actions in advance. Name the action and its scope, for example listing file names in the practice folder. The tool must ask before anything else. Destructive actions always need specific approval, even at Tier 0.

6.5 Third-party apps and scripts that access [Google Workspace / Microsoft 365] data must be approved by the workspace administrator. Use [access request route] if blocked. Do not move work to a personal account.

## 7. Secrets and access [AS-1 – AS-5]

7.1 Users **must not** paste Secrets into an AI Tool's chat or prompt, or write them into source code.

7.2 Secrets **must** be stored in an approved secret manager or environment-variable file that is excluded from version control.

7.3 AI Tools and AI Agents **must** be given only the minimum access needed: scoped to one project and one environment, read-only where possible, and time-limited where supported.

7.4 AI Tools and AI Agents **must not** be given Production, administrator, owner, or billing credentials.

7.5 The application must never send Secrets to a user’s browser or device. Only keys designed for public use may be included in the app delivered to a user, and the access rules behind them must be verified. Section 7.2 covers storage on the development computer.

7.6 Before using a paid service, set alerts and a hard spending limit. If the service has no hard limit, agree, approve and test a separate cut-off first. If neither is possible, leave the service out. Prepaid credit alone does not meet this requirement.

7.7 Repositories **must** have secret scanning enabled where the platform supports it.

## 8. Environments, backups, and destructive actions [EB-1 – EB-7]

8.1 Every Tier 1+ project **must** use version control (Git or the platform's version history) from the start, with a copy stored outside the User's device.

8.2 AI Tools **must** work only in a Development Environment. Production data and credentials **must not** be reachable from it.

8.3 Backups of Tier 2+ data **must** be stored where Production credentials cannot delete them, and a restore **must** be tested at least [quarterly].

8.4 A person **must** explicitly approve every Destructive Action proposed by an AI Tool, after seeing exactly what will be affected.

8.5 During a declared change freeze, AI Tools must have no write access to the affected systems. Check all routes, including local files, jobs and connected accounts. A chat instruction or a single read-only key is insufficient.

8.6 Infrastructure creation or teardown (for example `terraform apply/destroy`) **must** be performed only by the Engineering Owner after reviewing the planned changes.

8.7 Development, staging, and Production **must** use separate credentials. Backups **must** cover both database records and stored files, and restore tests **must** verify both in an isolated environment.

8.8 Tier 2 and 3 projects **must** have error tracking, proof that a test alert reached a named person and a successful recovery rehearsal. For a [first launch](../guides/first-launch.md), demonstrate how to withdraw the service and continue the work without it. For later releases, rehearse returning to the previous version. Account for records, files and work in progress.

## 9. Working with AI output [VO-1 – VO-6, CL-1 – CL-6]

9.1 Users **must** make changes in small steps, check each step works, and save a version before the next.

9.2 Users **must not** rely on an AI Tool's claims that work is complete, tested, secure, or irreversible without independent verification.

9.3 Users **must** write down, before building, what the project must and must not do, and check it after changes.

9.4 Project rules **must** be kept in a file the AI Tool reads each session (for example `CLAUDE.md`), not only in chat.

9.5 Users **must** check that any software package an AI Tool proposes is genuine and maintained before installing it.

9.6 Every loop, schedule, automation or AI Agent must have both a maximum run count and a maximum run time, a named recipient for failure alerts and a tested way to stop it. Check queued work as well.

9.7 Messaging features must use closed test delivery until reviewed. Test with invented recipients only. Set and verify daily limits per recipient and overall. Check whether an earlier send succeeded before trying again.

9.8 Users **must** seek technical help when a problem recurs after three attempts, when the project's tier increases, or when they do not understand a proposed change.

9.9 Projects with logins or AI features must limit requests per user and per network address (IP), with individual quotas for metered use. Outside calls must have a time limit and a maximum number of attempts including the first. If the outcome is unknown and repeating the action could cause harm, pause and alert the person responsible.

## 10. Security review before release [SR-1 – SR-11]

10.1 Before a Tier 2 or 3 project is shared outside the building team, the Technical Reviewer must sign [the check for this version](../procedures/PRO-02-pre-launch-security-check.md). Each applicable item must pass. Record a reason for each N/A. Unknown results block release.

10.2 The check **must** confirm at least that:
- no Secrets are exposed in code, history, or the browser;
- authentication uses an approved provider and is enforced on the server;
- every data store has access rules (for example Row Level Security) limited to the right user or role;
- the app has been tested logged out, as a second user, and with invalid inputs;
- state-changing requests are protected against CSRF;
- payment and entitlement checks are enforced on the server;
- loops and messages meet sections 9.6, 9.7 and 9.9 for this version, including any new connections;
- version history and an independent copy exist, records and uploads have been restored and verified where applicable, and the results required by section 8.8 are recorded for the proposed version;
- incoming data, uploads, and AI output are treated as untrusted;
- payment notifications are verified and handled safely if repeated, delayed or received out of order;
- AI features inside the app act only with the signed-in user's permissions; and
- personal data is private in storage, caches, and logs, with a written retention period.

10.2a Combine the general, feature and tier checks in [Checklist E](../checklists/E-launch-checks-by-feature.md#step-1-which-items-apply-to-me). For local adoption, insert [internal checklist location] here. Record reasons for exclusions. Public pages without logins still require the Tier 2 checks unless a higher tier applies.

10.2b The reviewer uses the isolated proposed version. The authorised release owner verifies live destinations and settings before opening access and returns dated evidence for that version. Keep secrets and private data out of the record. An outstanding confirmation means **Hold**. [A signed review can record a hold](forms/Release-example.md). The reviewer must verify closure before clearance.

10.3 The security check **must** be repeated after any major change, and when a platform announces a security fix that may affect existing projects.

## 11. Release to Production (Tier 3)

11.1 The Engineering Owner must check the successful recovery rehearsal and the named recipient of the test alert, approve this exact version through [change management process] and direct its release. Use the [release record](forms/Release-record.md).

11.2 AI Tools **must not** deploy directly to Production.

## 12. Incidents

12.1 Follow the emergency procedure. Stop the immediate harm first and stop the AI Tool and its remote jobs at the service. Call the authorised person immediately if you cannot confirm that activity has stopped. Preserve evidence privately.

12.2 Alert [security contact / channel] and the Technical Reviewer or Engineering Owner immediately. Give them an update within 15 minutes. Follow [PRO-03](../procedures/PRO-03-ai-damage-incident-response.md).

12.3 Have exposed Secrets revoked immediately. Verify that old credentials no longer work and arrange replacements following [PRO-04](../procedures/PRO-04-leaked-key-response.md).

12.4 Incident reviews **will** be blame-free and focus on improving controls.

## 13. Training

13.1 Before working on any Tier 1+ project, Users **must** complete [training name], covering the toolkit's best practices, session guide, and checklists, and sign the acknowledgement form.

13.2 Refresher training **must** be completed [annually].

## 14. Exceptions

14.1 Use the Exception Request Form. Obtain approval from [IT / Security] and, for Tier 3, the Engineering Owner before the exception takes effect. A manager’s endorsement, where locally required, cannot replace either decision.

14.2 Record the safeguards, owner and expiry in the Project Register. Exceptions must expire within [6 months]. Review them before expiry.

## 15. Compliance and enforcement

15.1 [IT / Security] may audit AI-Assisted Projects and AI Tool configuration for compliance.

15.2 Non-compliance may result in removal of AI Tool access, removal of the project from use, and action under [COMPANY NAME]'s [disciplinary policy]. Good-faith reporting of mistakes and incidents will not be penalised.

## 16. Related documents

- Vibe Coding Governance Toolkit: checklists A–D, procedures PRO-01 to PRO-05, best practices, session guide
- [Information Security Policy]
- [Acceptable Use Policy]
- [Data Protection / Privacy Policy]
- [Change Management Policy]
- [Incident Response Plan]

## 17. Revision history

| Version | Date | Author | Change |
|---|---|---|---|
| 1.0 | [date] | [name] | Initial adoption, based on the Vibe Coding Governance Toolkit, handbook edition 8 |
