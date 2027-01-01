# PRO-01 New project setup

**When:** Start on paper. Complete the safeguards before giving a tool access to a project.
**Who:** The builder. About 20 minutes.
**Controls:** RT-1, RT-5, EB-1, EB-2, AS-1, AS-3, AS-5, VO-4, PL-3

## Steps

1. **Write three to five requirements and at least three things your project must never do. Pick the tier.** Use the table in [POL-01](../policies/POL-01-risk-tiers-and-roles.md). Write it down.
2. **Above Tier 0, tell your manager and register the project.** Add a row to the project register: name, owner, tier, platform, what data it will touch.
3. **Find your reviewer** (Tier 2+). Get a name now, not the day before launch.
4. **Create the project with version history.**
   - On a code platform: create a Git repository (private) and make a first commit.
   - On an app-builder platform: arrange an approved private backup and turn on private GitHub sync or version history.
5. **Protect secrets from day one.**
   - Create a `.gitignore` file containing at least `.env`, `.env.*`, and `*.key`.
   - Decide where secrets will live (platform secret manager or `.env`). Never in chat.
6. **Use test data only.** Make a development database or copy with fake data. [Check every connection](../guides/practice-copy.md), including email, files and payments. No live data or credentials.
7. **Set alerts and hard spending limits or an approved tested cut-off** on every paid service the project uses (AI, email, cloud).
8. **Write the project rules file.** For Claude Code, copy [`guardrails/claude-code/CLAUDE.md.template`](../guardrails/claude-code/CLAUDE.md.template) to `CLAUDE.md` in your project and fill in the blanks.
9. **Review permissions.** Keep automatic approval off. The [example hook](../guardrails/) is untested. Have a reviewer assess it in an isolated sandbox first.
10. **Write your "done means" list.** In plain words: what should the app do, and what must it never do? (See the [session guide](../guides/structuring-a-vibe-coding-session.md).)

Done? Tick off [Checklist A](../checklists/A-before-you-start.md).
