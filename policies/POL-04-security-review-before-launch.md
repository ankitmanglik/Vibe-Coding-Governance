# POL-04 Security review before sharing or launch

**Purpose:** Stop apps from going live with doors left open.

**Plain-English background:**
- **Authentication** checks *who you are* (logging in).
- **Authorization** checks *what you're allowed to see* (your orders, not someone else's). A company sign-in establishes identity. The app must still check each requested action against the right record.
- **Row Level Security (RLS)** lets a database apply a rule to each record. What someone can read or change depends on the actual permissions, rules and route through the app. Check each role, including signed-out access, even if the setting is on.
- **CSRF** (cross-site request forgery) is a trick where another website makes a logged-in user's browser do something without them knowing.
- A **webhook** is a message another service sends to your app, such as "this customer just paid".
- **Untrusted input** is anything that comes from outside your server: forms, uploaded files, links, and text written by an AI model.

Several public reports describe missing login or access checks. *(T3)*

## SR-1 No Tier 2+ app goes public without the security check

- Complete [PRO-02 Pre-launch security check](../procedures/PRO-02-pre-launch-security-check.md) and get sign-off from the technical reviewer before sharing a Tier 2 or 3 app outside the building team. *(VC-03, VC-04, VC-16, VC-21, VC-23)*
- The `vibe-security-review` [skill](../plugin/skills/vibe-security-review/) can help the reviewer, but it does not replace the sign-off.

## SR-2 Every table has per-user access rules

- Every database table that stores user or business data has access rules (RLS or equivalent) switched on, and each rule is limited to the right user or role. *(VC-15, VC-18, VC-21)*
- "Allow all" or "public" rules require written justification from the reviewer.

## SR-3 Test as a stranger, not just as yourself

Testing only as yourself misses what a stranger or another user can see. *(VC-16)* Before launch, test:

1. **Logged out:** can you see anything private?
2. **As a second user:** can user B see or change user A's data by changing a number in the web address?
3. **Wrong input:** what happens with a wrong password or code? Does the error reveal anything (such as the correct code)? *(VC-28)*

## SR-4 Login checks happen on the server

- Login and permission checks must happen on the server, not only in the browser. *(VC-22)*
- Use the platform's built-in authentication rather than custom code.
- Sign-up, password reset, and one-time-code endpoints must be rate limited and checked. *(VC-19)*
- Forms that change data have CSRF protection (most frameworks provide it; check it is turned on). *(VC-04)*

## SR-5 Payment and paywall checks happen on the server

- Whether a user has paid is decided by the server, never by something the browser can change. *(VC-20)*

## SR-6 Re-check old projects after platform fixes

- When a platform announces a security fix, check whether it applies to existing projects or only new ones, and re-run the security check on your older projects. *(VC-17)*

## SR-7 Feature checks match what the app does

- Before launch, the builder lists the app's features (logins, payments, personal data, AI features, uploads, automations) using [Checklist E](../checklists/E-launch-checks-by-feature.md#step-1-which-items-apply-to-me). Combine Everyone, the features and the launch row for Tiers 2 and 3 or high traffic. Public access alone is Tier 2. Every applicable item must pass. Record a reason for each exclusion.
- A new feature added after launch (for example, adding payments to a free app) triggers the checks for that feature before it goes live.

## SR-8 Treat everything users send as untrusted

- The server validates all incoming data, and database queries are parameterized. *(E-7, E-20)*
- Text from users or from an AI model is shown as plain text, never run as code or HTML. *(E-21)*
- Uploads are limited by type, size, and processing; links the app fetches can't reach internal addresses. *(E-22, E-23)*

## SR-9 Payment messages are verified

- Payment webhooks check the provider's signature, and duplicate, late, or out-of-order events can't grant access or charge twice. *(E-30, E-31)*
- Prices and discounts are calculated on the server. Failed renewals, cancellations, and refunds are tested before launch. *(E-29, E-32)*

## SR-10 AI features act as the user, not as an admin

- An AI model or agent inside the app may only see and do what the signed-in user can. It never holds an admin or service key that bypasses access rules. *(E-25)*

## SR-11 Personal data stays private, including in files, caches, and logs

- File storage is private by default; caches never serve one user's page to another; logs don't contain secrets or personal details. *(E-33, E-34, E-35)*
- The project records how long each kind of data is kept and how a person's records and files are deleted on request. *(E-36)*
