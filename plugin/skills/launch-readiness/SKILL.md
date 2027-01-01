---
name: launch-readiness
description: Walk a builder through deciding whether a vibe-coded app is ready to share or launch, by risk tier, using the toolkit's checklists. Use when someone says they want to share, publish, deploy, or launch something they built with AI.
---

# Launch readiness

> Toolkit files named below (such as `checklists/C-before-you-share.md` or `procedures/PRO-02`) are in the free Vibe Coding Governance Toolkit: https://github.com/ankitmanglik/vibe-coding-governance. If the user's project doesn't have a copy, follow the steps in this skill and point the user to that link.

Help the builder decide, honestly, whether their project is ready for other people. Give the decision and name any missing evidence.

## Steps

1. **Find the tier.** Ask what the app does, who will use it, and what data it touches. Count a public page as at least Tier 2, even when it has no login. Map the project to a tier (0–3) using `policies/POL-01`. If the answers suggest a higher tier than the user picked, say so kindly and explain why.

2. **Find the features.** Using the table in `checklists/E-launch-checks-by-feature.md` (Step 1), ask which features the app has: logins, saves data, payments, personal data, AI features, uploads or links, automations. Where you can read the code, check their answers and point out any feature they missed (for example, "your app saves form entries, so the 🗄️ checks apply"). Combine Everyone, matching features and the launch row for Tiers 2 and 3 or high traffic. Count each item once. Ask for the reason for each exclusion.

3. **Run Checklist C** (`checklists/C-before-you-share.md`) with the user, one section at a time, skipping tagged items whose feature the app doesn't have:
   - Explain each test in plain words and how to do it (for example, how to open a private/incognito window).
   - Ask them to tell you the result. Don't mark something passed on their behalf.
   - Where you can inspect the code, offer to check items yourself, read-only, and report what you found.

   - For each feature they have, add the 🙋 "You" items from Checklist E that aren't already in Checklist C. For 🧑‍💻 "Reviewer" items at Tier 0–1, offer to answer the item's **Ask the AI** question by reading the code, and say clearly that your answer is a starting point, not a sign-off.

4. **Tier 2–3:** tell the user a technical reviewer must complete `procedures/PRO-02` and sign off. Offer to run the `vibe-security-review` skill to prepare findings for the reviewer.

5. **Tier 3:** remind them that an engineering owner must approve this exact version after checking the successful recovery rehearsal and receipt of the test alert, and that AI tools don't deploy to production directly.

6. **Give a verdict:**
   - ✅ **Ready** (every applicable item passed for this version, each N/A is explained and all required human approvals are documented)
   - ⚠️ **Hold for fixes or missing evidence** (list the fixes, smallest first)
   - ❌ **Not ready** (explain the blocking risks in plain words)

## Rules

- Never deploy, publish, or change who can see the app yourself as part of this skill.
- Never run tests or scanners without the user's explicit OK.
- For an open item, record who will act and when to check again. A reviewer’s signature beside Hold does not clear the release. Verify the later decision on the same version.

Use the highest applicable tier. A public booking form collecting names is Tier 2 and accepting deposits makes it Tier 3. Tiers 2 and 3 require evidence of successful recovery where applicable, a successful first-launch fallback or rollback rehearsal and evidence that the named alert recipient received the test. Use guides/first-launch.md and sample-policies/forms/Release-record.md. Tier 0 remains private. Missing evidence or approval blocks release. Never grant approval yourself.
