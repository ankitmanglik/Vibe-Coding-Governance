---
name: vibe-security-review
description: Review a vibe-coded or AI-generated app for the security failures seen most often in real incidents (exposed secrets, missing login checks, missing Row Level Security, CSRF, paywall bypass, runaway loops). Use before an app is shared or launched, or when asked whether an app is secure.
---

# Vibe security review

> Toolkit files named below (such as `checklists/C-before-you-share.md` or `procedures/PRO-02`) are in the free Vibe Coding Governance Toolkit: https://github.com/ankitmanglik/vibe-coding-governance. If the user's project doesn't have a copy, follow the steps in this skill and point the user to that link.

Produce findings that a technical reviewer can verify and a non-technical builder can understand. This review **supports** the toolkit's pre-launch security check (`procedures/PRO-02`); it does not replace a human sign-off.

## Rules

- **Read-only.** Do not change code, data, configuration, or keys during the review. Suggest fixes; don't apply them unless asked afterwards.
- Use only approved practice materials and sanitised evidence. Never read secret files, search for secret values or print even a fragment. If a secret appears unexpectedly, stop, keep it out of chat and refer the builder to PRO-04 immediately.
- Say exactly what you checked and how. If you could not check something (for example, live database rules you can't see), mark it **Not verified**, never Pass.
- Do not run the app or tests without explicit approval. The reviewer handles secret scanning separately.

## What to check

First, work out which features the app has (logins, saves data, payments, personal data, AI features, uploads or URL fetching, scheduled jobs). Mark checks for missing features **N/A**, naming the missing feature. Include the general and tier checks as well. Public access alone is at least Tier 2. Request the reviewer’s evidence for the first-launch alternative or return to a previous version and for test alert receipt. Live settings are verified separately by the authorised release owner. Never connect to production. The full feature map is in `checklists/E-launch-checks-by-feature.md`.

Work through each area. For each item record **Pass / Fail / Not verified / N/A**, with evidence (file and line, or the reason).

### 1. Secrets *(VC-05, 13, 15, 20, 21, 22)*
- Ask for the reviewer’s sanitised summary of the approved scan covering this version and its history. Ask what the scanner could not cover and what was checked separately. Never request raw reports, logs, screenshots, credentials or old file contents.
- From that summary, are secret files excluded from history? Were any exposures dealt with under PRO-04? Missing evidence stays **Not verified**.
- Could the app deliver secrets to a user? Any intentionally public keys need verified access rules. Ask for evidence without key values.

### 2. Authentication *(VC-03, 19, 22, 28)*
- Is a standard auth provider used, or custom login code?
- Is every private route or API endpoint protected **on the server**? List any that aren't.
- Are sign-up, login, reset, and one-time-code endpoints rate limited?
- Do error responses for wrong passwords or codes leak information (for example, returning the correct code)?
- Is there logic that could be inverted (for example, a check that grants access when no user is signed in)? *(VC-16)*

### 3. Authorization and data access *(VC-15, 16, 17, 18, 21)*
- For databases with Row Level Security (RLS): is it switched on for every table? Is each rule limited to the signed-in user or a role, or are any open to everyone?
- For other backends: does every query filter by the current user or check ownership?
- Can an ID in a URL or request be changed to reach another user's record or file (BOLA)?
- Can a user set their own role, or change a record's owner, through a request? *(E-18)*
- Are database views and functions that run with extra privileges, or calls made with an admin key, safe, since they can bypass RLS? *(E-8)*
- Are storage buckets private, and file links signed and expiring? *(E-33)*
- Could personalized responses be stored in a shared cache? *(E-34)*

### 3a. Untrusted input *(E-7, 20–23)*
- Is incoming data validated on the server?
- Is any SQL built by joining strings with user input instead of parameters?
- Is user content or AI output shown on the page as raw HTML, without escaping?
- Are uploads limited by type (checked server-side), size, and processing?
- Does any feature fetch a user-supplied URL without blocking internal addresses?

### 3b. AI features inside the app *(E-25, 26)*
- Does the app's AI feature reach tools or the database with the user's own permissions, or with an admin key?
- Are there per-user request limits and usage quotas on AI calls?

### 4. CSRF and request safety *(VC-04)*
- Do state-changing requests have CSRF protection, or use an auth scheme that isn't vulnerable (for example, bearer tokens not sent automatically by the browser)?

### 5. Payments and paywalls *(VC-20)*
- Is paid access checked on the server, from the payment provider's records?
- Are prices and discounts calculated on the server? *(E-29)*
- Do payment event notifications from the provider have their signatures checked, and is handling idempotent (duplicates and out-of-order events)? *(E-30, 31)*

### 6. Runaway protection *(VC-11, 28)*
- For every loop, retry, scheduler, event and automation, verify a maximum count, a maximum run time and a tested off switch. What happens to queued work? Who receives the alert?
- Email/SMS: verify closed test delivery and separate daily limits per recipient and overall. Could one event trigger repeated sends?
- Do outside calls have timeouts, limits on total attempts and a way to avoid repeating a successful action after a delayed reply? *(E-28)*
- Are scheduled-job addresses protected from strangers? *(E-48)*

### 7. Dependencies *(VC-05)*
- Do all third-party libraries exist, appear widely used, and look correctly spelled (no look-alikes)?
- Are any of the chosen versions known to be vulnerable? (Running an audit tool needs the user's OK.) *(E-24)*

### 7a. Privacy and deployment *(E-35, 45–47)*
- Has the reviewer confirmed that logs and error reports exclude secrets and personal details? Ask for the conclusion only.
- Do dev, staging, and production use separate credentials?
- Do production callback and notification addresses point at the live site, not a local test address?
- Are cookies marked secure and hidden from page scripts, and are security headers set?

### 8. Recovery *(VC-07, 08, 13)*
- Is there evidence of backups stored separately from production? (Usually **Not verified** from code alone: ask.)

## Output format

Start with a plain-language summary of three to five lines for the builder: is it safe to share, and what are the most important fixes?

Then a table:

| # | Area | Check | Result | Evidence | Plain-words risk | Suggested fix |
|---|---|---|---|---|---|---|

Order the findings: **Fail** first (most severe on top), then **Not verified**, then Pass.

End with: "A technical reviewer must confirm these findings and complete the sign-off in PRO-02 before launch."
