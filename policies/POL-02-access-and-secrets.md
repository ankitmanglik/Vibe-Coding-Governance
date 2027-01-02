# POL-02 Access and secrets

**Purpose:** Stop secret keys from leaking, and stop AI tools from having more power than the task needs.

A secret key acts like a password. A key that the service explicitly designed to be public is different. Check the access rules behind it.

## AS-1 Never paste secrets into chat or code

- Do not paste keys, passwords, or tokens into an AI chat, prompt, or source file. *(VC-05, VC-15, VC-20, VC-21, VC-22)*
- Keep secrets in the platform’s secret manager or a protected local settings file such as `.env`, outside version history and out of the AI’s reach. Keep secret values out of anything sent to the user’s browser or device.
- If you are unsure whether something is a secret, treat it as one.

## AS-2 Least privilege: the smallest key that does the job

- Give AI tools only keys scoped to **one project, one environment, and the minimum actions** (for example, read-only).
- **AI tools never receive production, admin, owner, or billing keys.** *(VC-08, VC-12)*
- Prefer keys that expire (hours or days, not forever).
- Delete keys you no longer use.

## AS-3 No secrets in the repository

- Add `.env` and similar files to `.gitignore` before the first commit.
- Enable secret scanning and push protection where available. Have the reviewer use an approved scanner and check its gaps privately. Give an AI only a summary free of secret values and private information.
- The [guardrail hook](../guardrails/) warns when the AI tries to write something that looks like a key into a file. *(VC-08, VC-15, VC-21)*

## AS-4 Keep secret keys out of the browser

- A visitor can inspect code and data delivered to their device. Treat a secret sent there as exposed. A private page can still reveal too much to the person allowed to open it. *(VC-15, VC-22)*
- Only keys designed to be public (often called "publishable" or "anon" keys) may appear in the browser, and only when the database's access rules ([SR-2](POL-04-security-review-before-launch.md)) are enforced and have been checked for the relevant roles.

## AS-5 Spending limits on every key

- Each paid service must have a hard spending limit or an approved and tested cut-off, with alerts at 50% and 80% to a named person.

## What to do if a secret leaks

Follow [PRO-04 Leaked key response](../procedures/PRO-04-leaked-key-response.md) immediately. Deleting the message or file is **not** enough: the key must be replaced.
