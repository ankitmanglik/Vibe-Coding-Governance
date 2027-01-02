# Vibe Coding Governance Toolkit

**Companion to Who Checked It? — The Vibe Coding Handbook, version 8**
2 January 2027

If you’ve made something with AI and someone’s asked for the link, start with [Checklist C](checklists/C-before-you-share.md). If you’ve only got an idea, give yourself ten minutes with [Your First Safe Build](first-build/README.md). It’s a reading list. You’ll break it on purpose.

**Something going wrong now?** [Stop the damage and raise the alarm](checklists/D-something-went-wrong.md). For an exposed password or secret key, [disable it immediately](procedures/PRO-04-leaked-key-response.md).

**About to add email or a scheduled job?** [Try the rehearsal with two invented recipients](guides/mail-rehearsal.md). It includes a late answer, a full queue and the decision to hold a release.

[Before you build](checklists/A-before-you-start.md) / [Is the practice copy separate?](guides/practice-copy.md) / [Release record](sample-policies/forms/Release-record.md) / [Worked decision](sample-policies/forms/Release-example.md) / [First launch](guides/first-launch.md) / [Source register](incidents/incidents.csv)

## Why this exists

I wanted to know what I’d have to check before I sent somebody the link. The [29 source notes](incidents/TRACEABILITY.md) turn up six related problems. Some are personal accounts. Others are research or company responses. We counted the two accounts of the PocketOS incident once. Look for VC-08 if you remember it as VC-13.

| Theme | What I’d ask |
|---|---|
| Destructive changes | If I lost it, could I get it back? |
| Keys | What can that key do, and who else has it? |
| Access | Can one customer see another’s records? |
| Automatic jobs | Who’ll hear if it keeps trying all night? The cost in VC-11 remains unresolved. |
| Unchecked changes | What did the AI change that I didn’t ask for? |
| Platforms | Can I still get to my work if the service changes? |

A form that takes names needs a signed technical review. If it starts taking deposits, it becomes Tier 3 and the engineering owner must approve each release as well. Keep the [decision for that exact version](sample-policies/forms/Release-record.md).

## Start here

**I'm a builder with no coding background**
1. Start on paper with the first two parts of [Checklist A](checklists/A-before-you-start.md). Check the practice copy and the permissions before the tool changes anything. See [Best practices](guides/best-practices.md).
2. Read [How to run a vibe coding session](guides/structuring-a-vibe-coding-session.md).
3. Use the [checklists](checklists/): A before you start, B every session, C before you share, D if something goes wrong.
4. Launching? [Checklist E](checklists/E-launch-checks-by-feature.md) shows which of 50 launch checks apply to the features you built (logins, payments, uploads, AI features...) so you can skip the rest.
5. App works but looks rough? Use the [UI/UX prompts](prompts/ui-ux-prompts.md) to audit and polish the screens safely.
6. Unfamiliar word? See the [glossary](guides/glossary.md).

**I'm adopting this for my organization**
1. Adopt the [sample policy](sample-policies/) (fill in the blanks); the [policies](policies/) folder explains the reasoning behind each rule.
2. Publish the [procedures](procedures/) where people will find them.
3. Deploy the [Claude skills](plugin/skills/) and the [guardrails](guardrails/).
4. Start a project register (POL-01, RT-5).

## What's inside

```
first-build/    A reading list you can build, break and restore offline
sample-policies/ Editable master policy, release record, forms and ISO 27001 / SOC 2 mapping
policies/       Org rules, each control with an ID (e.g. EB-2) and the incidents behind it
  POL-01 Risk tiers and roles          POL-05 Cost and automation limits
  POL-02 Access and secrets            POL-06 Verifying AI output
  POL-03 Environments and backups      POL-07 Platforms
  POL-04 Security review before launch
procedures/     Step-by-step
  PRO-01 New project setup             PRO-04 Leaked key response
  PRO-02 Pre-launch security check     PRO-05 Platform problems
  PRO-03 When an AI damages something
checklists/     Plain-language checklists for non-technical builders (A-D), plus
                E: the 50 launch checks sorted by feature
guides/         Best practices, session structure, glossary
prompts/        Copy-paste prompts: UI/UX audit and UI refinement
plugin/skills/  Claude skills (packaged as a plugin)
  safe-vibe-coding      Always-on guardrails while building
  vibe-session-coach    Walks a non-technical user through a structured session
  vibe-security-review  Read-only security review before launch
  launch-readiness      "Is this ready to share?" by risk tier
guardrails/     Claude Code settings + a Python 3.14 safety hook
incidents/      The incident log and traceability table
```

## Install the Claude skills as a plugin

The four skills are packaged as one Claude Code plugin called `vibe-coding-governance`, in the [plugin/](plugin/) folder. In Claude Code, type:

```
/plugin marketplace add ankitmanglik/vibe-coding-governance
/plugin install vibe-coding-governance@vibe-coding-governance-toolkit
```

Or from a terminal:

```bash
claude plugin marketplace add ankitmanglik/vibe-coding-governance
claude plugin install vibe-coding-governance@vibe-coding-governance-toolkit
```

On Claude Code 2.1.275 or later you can do it in one step:

```
/plugin install vibe-coding-governance --marketplace ankitmanglik/vibe-coding-governance
```

The skills then show up as `vibe-coding-governance:safe-vibe-coding`, `vibe-coding-governance:vibe-session-coach`, `vibe-coding-governance:vibe-security-review`, and `vibe-coding-governance:launch-readiness`.

**What the plugin does:** it adds four skills, which are written instructions for Claude. It runs no code, installs no packages, sends no data anywhere, and doesn't change your permission settings. The safety hook in [guardrails/](guardrails/) is **not** switched on by the plugin; set it up yourself if you want it. See the plugin's [privacy policy](plugin/PRIVACY.md).

## Other ways to use the Claude skills

- **Claude Code:** copy a skill folder (for example `plugin/skills/safe-vibe-coding/`) into your project's `.claude/skills/` folder, or into `~/.claude/skills/` to use it everywhere.
- **Claude apps:** upload the skill folder as a zip in Settings → Capabilities → Skills.
- **Organizations:** admins can make the skills available to everyone.

## Status

Handbook edition 8. The optional guardrail hook remains untested. Ask a reviewer to assess it in an isolated sandbox before considering use. The handbook edition number is separate from plugin versions.

## Contributing

New incidents, fixes, and guardrails for other tools are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).

## Disclaimer

This toolkit reduces risk; it doesn't eliminate it. It is not legal or compliance advice. Incident summaries are based on public reports linked in the log and may contain inaccuracies.
