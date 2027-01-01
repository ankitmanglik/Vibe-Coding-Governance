# POL-01 Risk tiers and roles

**Purpose:** Let anyone in the organization build with AI, while matching the safety steps to how much damage a project could do.

**Applies to:** Everyone who uses an AI tool to create software, scripts, automations, spreadsheets with code, or apps. This includes people with no coding background.

## RT-1 Classify every project before you start

Pick the **highest** tier that fits. If you are unsure, pick the higher one.

| Tier | Plain description | Examples | What is required |
|---|---|---|---|
| **0 Sandbox** | Private, isolated experiment with invented data and no higher risks. | A reading list made with invented titles. | Checklist A before starting and B as you work. Reclassify before sharing. |
| **1 Internal** | Ordinary work for one person or one team with none of the higher risks. | A local sorter for public route codes. | Checklists A to C. Register the project and tell your manager. |
| **2 Sensitive** | Private, customer or financial data, logins, messages to others, outside users or public internet access, even without a login. | A public booking form that takes names. | Tier 1 plus a named technical reviewer before building, signed checks for this version, a successful rehearsal and working alerts. |
| **3 Critical** | Payments, paid access, infrastructure or essential operations that cannot wait. | Add deposits to that form, or run a dispatch list without which the vans cannot leave. | Tier 2 plus an engineering owner who checks the rehearsal and the named alert recipient and approves every release. |

Count uncertainty as yes and choose the highest applicable tier. A public address alone means at least Tier 2. A single essential operation is enough for Tier 3. Check again after a change. Record the tier in the project's `README` or in the [project register](#rt-5-keep-a-project-register).

## RT-2 Reviewers by tier

- **Tier 0–1.** Self-review. A Tier 0 project stays private.
- **Tiers 2 and 3.** Agree on a named reviewer before building. They sign the [pre-launch check](../procedures/PRO-02-pre-launch-security-check.md) for this version. A fail, unknown answer or missing approval holds the release. Each N/A needs a reason.
- **Tier 3.** The [engineering owner approves and directs every release](../sample-policies/forms/Release-record.md). They check the rehearsal and who received the test alert. The AI never accesses the live system.

## RT-3 Approved tools and modes

- Use only AI coding tools on the organization's approved list (see [POL-07](POL-07-platforms.md)).
- **Keep automatic approval off at every tier.** If the tool cannot wait for permission, use it for discussion only, without access to the project. *(VC-09, VC-10)*
- Only a reviewer can clear specific low-risk actions in advance. Write down each action and where it may run, for example listing file names in the practice folder. Everything else needs permission first. Destructive actions always need approval, even at Tier 0. Have [example settings](../guardrails/) reviewed. The hook is untested.

## RT-4 Training before use

Before building anything above Tier 0, a person must read:

1. [Best practices](../guides/best-practices.md)
2. [How to run a vibe coding session](../guides/structuring-a-vibe-coding-session.md)
3. The [checklists](../checklists/)

## RT-5 Keep a project register

Keep one shared list (a spreadsheet is fine) of every vibe-coded project above Tier 0, with: name, owner, tier, where it lives, what data it touches, reviewer, and the date it was last reviewed. Record the next review within six months. Reassess sooner if the use, features or tier change. A project that nobody remembers is a project nobody secures. *(VC-17, VC-26)*

## Roles

| Role | Responsibility |
|---|---|
| **Builder** | Follows the checklists, picks the tier honestly, asks for help early. |
| **Technical reviewer** | Runs or checks the pre-launch security check for Tier 2+. |
| **Engineering owner** | Owns Tier 3 releases, production access, and infrastructure. |
| **Tool admin** | Maintains the approved tools list and guardrail settings. |
| **Security contact** | Receives incident reports ([PRO-03](../procedures/PRO-03-ai-damage-incident-response.md), [PRO-04](../procedures/PRO-04-leaked-key-response.md)). |
