# Checklist A. Before you start

## Before you describe the project

You can do this on paper. If you have a blank page, start here.

- [ ] I can say what I want in two sentences and name the people who will use it.
- [ ] I know what information it will hold, who may see or change it and what is private.
- [ ] I’ve written three to five things it must do and at least three things it must never do.
- [ ] I’ve chosen the highest tier below. If I’m unsure, I take the higher one.

| First description that fits | What I do |
|---|---|
| **Tier 3. Critical** — takes or moves money, grants paid access, controls infrastructure or does essential work that can’t wait | All Tier 2 requirements. Name the engineering owner before release. They approve every release and take charge of it. |
| **Tier 2. Sensitive** — personal, customer, confidential or financial information, logins, messages to other people, use outside my team or public internet access, even without a login | All Tier 1 requirements. Agree on a technical reviewer before building. Require their sign-off for this version. |
| **Tier 1. Internal** — ordinary work for me or one team, with none of the higher risks | Register it, tell my manager and complete A to C. |
| **Tier 0. Sandbox** — private isolated experiment, invented data, nothing shared and none of the higher risks | Use A and B. Check the tier again before anything changes. |

A booking form that collects names is Tier 2. Add deposits and it’s Tier 3. If the vans can’t leave without your dispatch list, that’s Tier 3 even if only you use it.

- [ ] Above Tier 0 I’ve completed the [required training](../policies/POL-01-risk-tiers-and-roles.md#rt-4-training-before-use), told my manager, registered the project and set the next review within six months.
- [ ] At Tier 2 or 3 a named technical reviewer has agreed to help. If I haven’t found one, I can still sketch the screens and write my brief.
- [ ] I’ve marked the general, feature and tier checks that apply in [Checklist E](E-launch-checks-by-feature.md).

## Before the tool makes changes

Finish both parts before asking the tool to create even the rules file. If it starts work as soon as you press Enter, keep it away from the project. Plan on paper until you can approve the work first.

- [ ] I’m using an approved tool within its permitted tier. I’ve switched off automatic approval. My reviewer has listed any harmless actions the tool may take without asking and where it may take them. It always asks before anything destructive, even at Tier 0.
- [ ] I’ve [checked the practice copy](../guides/practice-copy.md). It has invented records, separate storage and separate keys. Messages cannot reach real inboxes. Payments are off or in test mode.
- [ ] Passwords and keys stay out of chat, code and saved history. The tool cannot read my secret files. I know what the first save point will include.
- [ ] For every paid service I’ve set alerts and [a hard limit or an approved, tested cut-off](../policies/POL-05-cost-and-automation-limits.md). What happens at zero? I’ve checked for automatic top-ups and delays.
- [ ] I know how to stop the tool and any jobs it can start.

## Once the first version works

- [ ] I saved it, tried going back and checked which files came back. I know what records and uploads need separate backups.

[First safe build](../first-build/README.md) / [Checklist B](B-every-session.md) / [Risk policy](../policies/POL-01-risk-tiers-and-roles.md)
