# PRO-01 New project setup

**When:** Start on paper. Complete the safeguards before giving a tool access to a project.
**Who:** The builder. About 20 minutes.
**Controls:** RT-1, RT-5, EB-1, EB-2, AS-1, AS-3, AS-5, VO-4, PL-3

## Steps

1. **Write three to five requirements and at least three things your project must never do. Pick the tier.** Use the table in [POL-01](../policies/POL-01-risk-tiers-and-roles.md). Write it down.
2. **Above Tier 0, complete the required training, tell your manager and register the project.** Add a row to the project register: name, owner, tier, platform, what data it will touch.
3. **Find your reviewer** (Tier 2+). Get a name now, not the day before launch.
4. **Check the tool before you connect it.** Choose an approved tool and turn off automatic approval. Record any specific low-risk actions a reviewer has cleared in advance. Check that everything else waits for permission. Know how to stop it and its jobs. The [example hook](../guardrails/) is untested.
5. **Before using a paid service, set its limit and alerts.** If it has no hard cap, get an alternative cut-off approved and tested first, or leave it out. [What happens when prepaid credit runs out?](../policies/POL-05-cost-and-automation-limits.md)
6. **Check the practice copy with the person who set it up.** [Verify the connections](../guides/practice-copy.md) for records, files, email and payments. No real recipients, data or live services. Repeat for each new connection before using it. For a blank project, start in a separate empty folder with nothing connected.
7. **Protect secrets before the first save.** Use the platform’s secret manager or protected settings outside the AI’s reach. Exclude secret files from version history. For Git, check exclusions such as `.env`, `.env.*` and `*.key`. Have a reviewer check any existing history privately. An exclusion won’t remove an earlier copy.
8. **Check the first two parts of [Checklist A](../checklists/A-before-you-start.md).** Ask for the plan and the names of the files involved. Wait until you understand it before giving permission. Arrange private version history and a separate backup. Check the list of files before making a save point. With an empty folder, save as soon as you have something to keep.
9. **Review the rules before saving them.** Read any existing instructions first. For Claude Code, adapt the [template](../guardrails/claude-code/CLAUDE.md.template). Approve the exact change, keep earlier rules you still need and verify the result.
10. **Try going back** when the first version works. Finish the last part of Checklist A. Keep [Checklist B](../checklists/B-every-session.md) beside you while you build.
