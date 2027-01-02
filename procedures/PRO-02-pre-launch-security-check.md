# PRO-02 Pre-launch security check

**When:** Before a Tier 2 or 3 app is used by anyone outside the building team, and again after any major change.
**Who:** The builder prepares; the technical reviewer verifies and signs off.
**Controls:** SR-1 to SR-11, AS-1 to AS-5, CL-1 to CL-6, EB-2, EB-3, EB-7

Record the result of each check as **Pass**, **Fail**, or **N/A** (with a reason). Any **Fail** or unknown result blocks launch. Sign the result as **Hold** or **Passed for this version**. A signature alone is not approval. Give each open item a responsible person and a date to check again.

**Which checks apply:** tags show the feature a check depends on (🗄️ saves data, 🔑 logins, 💳 payments, 👤 personal data, 🤖 AI features, 📎 uploads and links, ⏰ automations, 🚀 Tier 2, Tier 3 or high traffic). Consider untagged checks for every project. Record why any item cannot apply. Select Everyone, all applicable features and the launch row for Tiers 2 and 3 or high traffic. Public access counts even without a login. If the app doesn't have the feature, mark **N/A: no <feature>**. The builder's feature list from [Checklist E](../checklists/E-launch-checks-by-feature.md#step-1-which-items-apply-to-me) is the starting point; confirm it against the code. *(E-n)* numbers point to the plain-English version of each check.

Before running any scanner, test suite, or load test, confirm with the builder what will run and where. Never run them against production.

**Who checks which copy?** Use a private practice copy of the proposed version, invented data and closed test services. The reviewer needs no live login for this work. An authorised release owner checks the actual version, destinations and settings separately before opening access. For a first launch, keep it closed to customers while those final checks take place. Return the date, version, result and protected evidence reference to the reviewer. Leave the release on hold if these checks cannot yet be confirmed. An AI tool must have no access to production.

## 1. Secrets *(VC-05, 08, 15, 20, 21, 22)*

- [ ] The reviewer has used an approved secret scanner on the project and its history, checked any gaps separately and confirmed no exposed secrets remain active. Follow [PRO-04](PRO-04-leaked-key-response.md) on discovery. Keep raw results out of chat.
- [ ] On the proposed version in the isolated practice environment, confirm that the browser receives no private credentials. Verify access restrictions behind any deliberately public key. Record the result without copying values.
- [ ] Every key has the minimum permissions. Each paid service has an effective spending limit.
- [ ] Any key that was ever exposed has been **rotated** (replaced), not just removed ([PRO-04](PRO-04-leaked-key-response.md)). *(E-19)*
- [ ] Development, staging, and production use separate credentials and databases. *(E-45)*

## 2. Login *(VC-03, 04, 16, 19, 22, 28)*

- [ ] Uses the platform's built-in authentication, not custom login code.
- [ ] Every private page and every data request checks login **and permission** on the server, inside each protected endpoint. *(E-16)*
- [ ] 🔑 Users cannot change their own role or the owner of a record (no self-assigned admin, no ownership transfer through a request). *(E-18)*
- [ ] 🔑 Password-reset and magic links expire and work only once. Sessions expire; logout and revoked access take effect immediately. *(E-14, E-15)*
- [ ] Sign-up, login, password reset, and one-time-code endpoints are rate limited.
- [ ] A wrong password or code shows a generic error and reveals nothing else (check the network response, not just the screen).
- [ ] Forms that change data have CSRF protection, or the framework's protection is confirmed on.
- [ ] 🔑 Pages with personal data are never stored in shared caches (CDN or server caches vary by user, or are marked private / no-store). *(E-34)*

## 3. Data access *(VC-15, 16, 17, 18, 21)*

- [ ] Row Level Security (or equivalent) is ON for every table.
- [ ] Every access rule is limited to the owning user or a role; none are "allow all" without written justification.
- [ ] 🗄️ Database views and privileged functions (for example `SECURITY DEFINER` functions, service-role calls) are audited too: they can bypass RLS. *(E-8)*
- [ ] **Stranger test:** logged out, try every page and data address. Nothing private is visible.
- [ ] **Neighbour test:** with two test accounts, user B cannot read or change user A's data, including by changing IDs in the web address or request. Repeat for **files**. *(E-17)*
- [ ] 📎 👤 Storage buckets holding user files are private; download links are signed and expire. *(E-33)*

## 3a. Input safety

- [ ] 🗄️ All incoming data is validated on the server (type, length, allowed values), not only in the browser. *(E-7)*
- [ ] 🗄️ All database queries are parameterized or use the ORM safely; no SQL built by joining user text. *(E-20)*
- [ ] 🗄️ 🤖 User content and AI output are escaped or sanitized before being shown as HTML; AI output that triggers actions or links is validated. *(E-21)*
- [ ] 📎 Uploads are restricted by type (checked on the server, not just the file name), size, and count; files are not executed, and any processing (image resizing, PDF parsing) is sandboxed or limited. *(E-22)*
- [ ] 📎 Any feature that fetches a user-supplied URL blocks internal and private addresses (localhost, 10.x, 192.168.x, 169.254.169.254 cloud metadata) and limits redirects. *(E-23)*
- [ ] Dependencies have been scanned (for example `npm audit`, `pip-audit`, Dependabot) and known vulnerabilities patched or accepted in writing. *(E-24)*

## 3b. AI features 🤖

- [ ] Any AI model or agent inside the app acts with the **current user's** permissions, never an admin or service key. Tools it can call enforce the same access checks as the rest of the app. *(E-25)*
- [ ] Per-user request limits and usage quotas cap what one user (or bot) can spend. *(E-26)*

## 4. Money *(VC-20)*

- [ ] Paid features are checked on the server. Changing something in the browser does not unlock them.
- [ ] 💳 Prices, discounts, and coupon codes are calculated on the server from trusted records; the browser never sends the amount to charge. *(E-29)*
- [ ] 💳 Payment webhooks verify the provider's signature and reject anything unsigned. *(E-30)*
- [ ] 💳 Webhook handling is idempotent: duplicate, delayed, and out-of-order events don't double-grant or double-charge. *(E-31)*
- [ ] 💳 Failed renewals, cancellations, refunds, and plan changes were tested in the provider's test mode and update access correctly. *(E-32)*

## 5. Runaway protection *(VC-11, 28)*

- [ ] Reconcile the enabled jobs, schedules, loops and agents with this version’s list. Each has a maximum run count, a maximum run time and a tested off switch. Verify the queue and the failure alert. Hold the affected release for any missing result.
- [ ] ⏰ Scheduled-job and webhook endpoints can't be triggered by strangers (secret or signature required), and failed background work is retried a bounded number of times or reported. *(E-48)*
- [ ] Calls to outside services have timeouts, a total attempt limit including the first and increasing waits between retries. Simulate a delayed response. Verify the first result before repeating any action that could cause harm. *(E-28)*
- [ ] 🔑 🤖 Sign-up, login, and expensive endpoints have request limits per user and per IP. *(E-26)*
- [ ] Email and SMS have daily caps per recipient and overall. Verify both limits and duplicate prevention with real delivery disabled. Use a [closed test inbox](../guides/mail-rehearsal.md). The release owner checks the actual destination settings separately.
- [ ] Hard caps or approved, tested cut-offs and alerts are set on all paid services, with a known emergency cut-off. *(E-27)*

## 6. Recovery *(VC-07, 08)*

- [ ] Backups exist, are stored outside the production account's reach, and one restore has been tested.
- [ ] 📎 Uploaded files are backed up separately from database records. *(E-37)*
- [ ] The restore test was done in an isolated environment and both data **and** files were verified, not just "the job succeeded". *(E-38)*
- [ ] 🚀 [First launch](../guides/first-launch.md) — withdraw the practice app and carry on safely without it. Update — return to the previous version and verify the database, settings and files. Record the successful rehearsal and account for work received in the meantime. *(E-50)*
- [ ] Identify the proposed version in Git or equivalent platform history. Confirm that a private copy exists off the builder’s device, separate from the working project, and that the version can be retrieved.

## 6a. Privacy 👤

- [ ] Logs and error reports redact passwords, keys, tokens, card data, and personal details. *(E-35)*
- [ ] Retention is written down for records, files, and any search or AI indexes, and deleting a user removes all three. *(E-36)*

## 6b. Reliability

- [ ] 🗄️ List pages are paginated and common queries have indexes. *(E-9)*
- [ ] 🗄️ Duplicate submissions and simultaneous edits can't create duplicate records or silently overwrite each other (unique constraints, idempotency keys, or version checks). *(E-10)*
- [ ] 🗄️ Database connection pooling is configured and the expected traffic stays within connection limits. *(E-11)*
- [ ] 🗄️ Migrations were run first on a staging database with realistic data. *(E-12)*
- [ ] 🤖 ⏰ Outages, timeouts, and rate limits from outside services were simulated; the app shows a clear message and recovers. *(E-42)*
- [ ] 🚀 A load test with realistic data volumes and traffic was run against a non-production environment. *(E-43)*
- [ ] The test suite, type checks, linter, and a production build all pass. *(E-44)*

## 6c. Deployment and monitoring

- [ ] 🔑 💳 The authorised release owner confirmed the live domains, login and payment destinations and environment settings for this version. Record the dated evidence without any credentials. *(E-46)*
- [ ] HTTPS is enforced; cookies are `Secure`, `HttpOnly`, and `SameSite`; security headers (CSP, HSTS, X-Content-Type-Options, frame protection) are set. *(E-47)*
- [ ] 🚀 Error tracking and availability checks are on. The named recipient confirmed a test alert. Record the name and time. *(E-49)*

## 7. Platform *(VC-17, 23)*

- [ ] The platform is on the approved list for this tier.
- [ ] Any recent platform security notices have been checked for whether they affect this project.

## Sign-off

Use a separate [release record](../sample-policies/forms/Release-record.md) for each version. A booking form that starts taking deposits becomes Tier 3. Hold it until the engineering owner has approved this release, even if the reviewer has signed.

| Item | Record |
|---|---|
| Project, exact version, tier and builder | |
| Evidence for each applicable pass | |
| N/A items and the reason for each | |
| Failed or unknown results, evidence still needed, person responsible and next check date for each | |
| Dated successful recovery of data and separate files, where applicable | |
| Rehearsal of the first-launch fallback or previous version, date and outcome | |
| Authorised verification of live settings, version, date and evidence reference | |
| Person who received the test alert, date and evidence | |
| Technical reviewer, decision, signature and date | |
| Tier 3 engineering owner, decision, signature and date | |
| Release decision and next project review within six months | |

Keep a signed hold on file. Once outstanding results have been verified, date the new decision for that version. See the [completed record](../sample-policies/forms/Release-example.md). Any failed or unanswered item blocks release. Neither an AI review nor a list of issues constitutes approval. A Tier 3 release requires both decisions for this version.
