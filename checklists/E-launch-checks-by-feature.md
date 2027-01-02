# Checklist E: Launch checks by feature

This is the full **50-item pre-launch list**, rewritten in plain English and sorted by *what your app does*. Most apps don't need all 50. Use the table in Step 1 to find the ones that apply to you, and skip the rest.

Use it alongside [Checklist C](C-before-you-share.md). Checklist C is the short version everyone does; this list adds the checks for specific features (logins, payments, uploads, and so on).

## Step 1: Which items apply to me?

Tick every feature your app has. Then do the items listed next to each ticked feature.

| Tag | Your app has this if... | Items to do |
|---|---|---|
| 🌐 **Everyone** | Anyone other than you will use it. (Always applies.) | 1, 2, 3, 4, 5, 6, 19, 24, 27, 39, 40, 41, 44, 47 |
| 🗄️ **Saves data** | It remembers anything between visits: a database, a spreadsheet it writes to, saved forms. | 7, 8, 9, 10, 11, 12, 20, 21, 37, 38, 45 |
| 🔑 **Logins** | People create accounts or sign in. | 13, 14, 15, 16, 17, 18, 26, 34, 46 |
| 💳 **Payments** | It charges money, has paid plans, discounts, or subscriptions. | 29, 30, 31, 32, 46 |
| 👤 **Personal data** | It stores names, emails, phone numbers, addresses, health, or customer details. | 33, 35, 36 |
| 🤖 **AI features** | Your app itself talks to an AI model (a chatbot, "summarize this", AI-written replies). | 21, 25, 26, 28, 42 |
| 📎 **Uploads & links** | Users can upload files (photos, PDFs) or paste a web link that the app opens or imports. | 17, 22, 23, 33, 37, 38 |
| ⏰ **Automations** | Things happen on their own: scheduled jobs, automatic emails, background tasks, connections to other services. | 28, 42, 48 |
| 🚀 **Real launch** | It's Tier 2 or 3 (see [Checklist A](A-before-you-start.md)), or you expect lots of users. | 43, 49, 50 |

**Just a public page?** A page that anyone can visit is at least Tier 2, even if it has no login. With no other features, take the 14 Everyone items and add 43, 49 and 50 from Real launch. That gives you 17 to consider. Record a reason beside anything that doesn’t apply. If you add a feature, add its row as well.

Combine Everyone, every feature that applies and the Real launch row for Tiers 2 and 3 or high traffic. Use the highest applicable tier. Do each item once, even if it appears in several rows.

## Step 2: Who does each check?

Each item below says who can do it:

- **🙋 You:** no coding needed. You click around and look.
- **🧑‍💻 Reviewer:** needs someone who can read code. At Tier 0–1 you may not have a reviewer: paste the **Ask the AI** question into your AI tool instead, and treat its answer as a starting point, not proof. At Tier 2–3 the reviewer records these in [PRO-02](../procedures/PRO-02-pre-launch-security-check.md).

**Before asking the AI to run anything** (tests, scanners, tools), check what it will run and say yes yourself. Never let it run things on the live app.

## Step 3: The checks

### Looks and feels right

| # | Applies if | Check | Who |
|---|---|---|---|
| 1 | 🌐 | **Works on a phone, a tablet, and a computer.** Open it on each (or shrink your browser window). Nothing overlaps, gets cut off, or needs sideways scrolling. | 🙋 |
| 2 | 🌐 | **Looks consistent.** Same fonts, colours, spacing, and button styles everywhere. *(Polish: nice to have, not a blocker.)* | 🙋 |
| 3 | 🌐 | **Always tells you what's happening.** While loading, it shows it's loading. With nothing to show, it says so ("No orders yet"). When something fails, it says what went wrong. When something works, it confirms it. | 🙋 |
| 4 | 🌐 | **Every button and link works.** Click every one. None do nothing, go to a blank page, or show "404". | 🙋 |
| 5 | 🌐 | **Forms keep what you typed after a mistake.** Fill in a long form, make one field wrong, submit. You should only need to fix that field, not retype everything. | 🙋 |
| 6 | 🌐 | **Usable by everyone.** Text is easy to read against its background. You can finish without a mouse. Try Tab and Shift+Tab to move, Enter for a link, Space for a checkbox and arrows for a group of options. Every form box has a label. You can see which box is selected. | 🙋 |

### Logging in *(details in [Checklist C](C-before-you-share.md))*

| # | Applies if | Check | Who |
|---|---|---|---|
| 13 | 🔑 | **First visit.** For open sign-up, use a fresh invented address. Look in the test inbox and check that the link leads to the practice app. For invitation-only access, try an invited test user and a separate uninvited test account. Only the invited user gets in. | 🙋 |
| 14 | 🔑 | **Password reset works.** Use the test inbox. Confirm that a used link and one past its expiry time both fail. | 🙋 |
| 15 | 🔑 | **Logging out really logs you out.** Log out, then press the browser's Back button. You should not see private pages. If an admin removes someone's access, that person is locked out straight away. | 🙋 |
| 16 | 🔑 | **The server checks who you are on every private request**, not just the screen. *Ask the AI: "List every private page and data request. For each, show me the line where the server checks the user is logged in and allowed."* | 🧑‍💻 |
| 17 | 🔑 📎 | **Nobody can see someone else's records or files.** This is the "neighbour test" in Checklist C. Also try it with file links: copy the link to one of user A's uploaded files and open it as user B or logged out. | 🙋 🧑‍💻 |
| 18 | 🔑 | **Users can't make themselves an admin** or take ownership of someone else's things. *Ask the AI: "Can a normal user change their own role, or the owner of a record, by editing a request? Show me where this is blocked."* | 🧑‍💻 |

### Keeping secrets and attackers out

| # | Applies if | Check | Who |
|---|---|---|---|
| 19 | 🌐 | **No secret keys are exposed.** Covered by the "Are secrets hidden?" section of Checklist C. If a key was ever exposed, **replace it** ([PRO-04](../procedures/PRO-04-leaked-key-response.md)); deleting it is not enough. | 🙋 🧑‍💻 |
| 20 | 🗄️ | **Database searches can't be hijacked by what people type.** *Ask the AI: "Do any database queries build SQL by joining text from users? They should all use parameterized queries."* | 🧑‍💻 |
| 21 | 🤖 🗄️ | **Plain text stays plain.** Check saved entries and any generated text against the intended display. Report unexpected formatting. A reviewer checks how the app handles content. Formatting alone cannot establish whether code ran. | 🙋 🧑‍💻 |
| 22 | 📎 | **Uploads are limited.** Only the file types you expect (for example images), a maximum size, and nothing runs when uploaded. Try uploading a huge file and a file with the wrong type: both should be refused politely. | 🙋 🧑‍💻 |
| 23 | 📎 | **"Import from a link" can't be pointed at private places.** *Ask the AI: "If a user pastes a link, could they make the server open an internal address (like localhost or 169.254.169.254)? Show me what blocks it."* | 🧑‍💻 |
| 24 | 🌐 | **Borrowed code (packages) has no known security holes.** *Ask the AI: "Check our packages for known vulnerabilities and tell me which need updating."* (Say yes only after you see what it will run.) | 🧑‍💻 |
| 25 | 🤖 | **Your app's AI can only do what the user could do.** Logged in as user B, ask the in-app AI to show you user A's data or do an admin task. It must refuse. | 🙋 🧑‍💻 |

### Money and limits

| # | Applies if | Check | Who |
|---|---|---|---|
| 26 | 🔑 🤖 | **Limit requests per user and per network address (IP).** Check sign-up, login and expensive actions. Set individual quotas for anything charged by use. | 🧑‍💻 |
| 27 | 🌐 | **A hard cap or approved tested cut-off, alerts and an emergency off switch** on every paid service. Already in Checklists A and C. Check you know how to switch each one off in an emergency. | 🙋 |
| 28 | 🤖 ⏰ | **Outside calls have a time limit and a maximum number of attempts, including the first.** Try a delayed reply. Verify whether the first action succeeded before repeating it. If unsure, pause and ask the person responsible. | 🧑‍💻 |
| 29 | 💳 | **Prices, discounts, and paid access are decided by the server.** The "free lunch test" in Checklist C, plus: try a fake discount code, and ask the AI "Could someone change the price in the browser before paying?" | 🙋 🧑‍💻 |
| 30 | 💳 | **Payment notifications are checked as genuine.** When the payment provider tells your app "this person paid" (a *webhook*), the app checks the signature so nobody can fake it. | 🧑‍💻 |
| 31 | 💳 | **The same payment arriving twice, late, or out of order doesn't break anything.** Nobody gets charged twice or given access twice. | 🧑‍💻 |
| 32 | 💳 | **The unhappy paths work.** In the payment provider's test mode, try: a card that fails, cancelling, a refund, a subscription renewal that fails. Access should change correctly each time. | 🙋 |

### Data and privacy

| # | Applies if | Check | Who |
|---|---|---|---|
| 33 | 👤 📎 | **Stored files aren't public.** Storage folders ("buckets") holding user files are private. Logged out, try opening a file link you copied while logged in: it should be refused. | 🙋 🧑‍💻 |
| 34 | 🔑 | **One user's private page is never shown to another** because of speed-up shortcuts (caching). Log in as A, then as B on another device: B never sees A's name or data. | 🙋 🧑‍💻 |
| 35 | 👤 | **Logs keep secrets and private details out.** Have the reviewer check what gets recorded using invented data. Keep the logs out of the chat. Record what was checked and what still needs attention. | 🧑‍💻 |
| 36 | 👤 | **You've decided how long you keep data, and how to delete it.** Write it down. If someone asks you to delete their account, can you remove their records **and** their files? | 🙋 |
| 37 | 🗄️ 📎 | **Database and uploaded files are both backed up.** They're usually stored in different places, so check each one has its own backup. | 🧑‍💻 |
| 38 | 🗄️ 📎 | **We successfully restored a backup** into an isolated, protected copy, checked the newest expected record and opened a sample of any restored files. Record the result and date. | 🧑‍💻 |

### Works under real use

| # | Applies if | Check | Who |
|---|---|---|---|
| 39 | 🌐 | **The full journey works for a brand-new user.** With a fresh account, go from first visit to the main goal (sign up, buy, book, whatever your app is for) without help. | 🙋 |
| 40 | 🌐 | **Silly inputs don't break it.** Leave required boxes empty. Type letters in a number box. Paste a very long paragraph. Use emoji. You should get a friendly message, never a crash or blank screen. | 🙋 |
| 41 | 🌐 | **Impatient users don't break it.** Double-click "Submit" or "Pay". Open the same page in two tabs and save in both. Close the tab halfway through. Nothing should be duplicated or lost. | 🙋 |
| 42 | 🤖 ⏰ | **When another service is down, your app says so politely** instead of crashing or spinning forever. | 🧑‍💻 |
| 43 | 🚀 | **It copes with the number of users and amount of data you expect.** A reviewer runs a load test against a practice copy, never the live app. | 🧑‍💻 |
| 44 | 🌐 | **The project's own checks pass.** *Ask the AI: "What tests, type checks, lint, and build commands does this project have? Tell me what each does before running them."* Approve, then all should pass. | 🧑‍💻 |

### Database health

| # | Applies if | Check | Who |
|---|---|---|---|
| 7 | 🗄️ | **The server double-checks everything it receives**, not just the form in the browser (which anyone can bypass). | 🧑‍💻 |
| 8 | 🗄️ | **Database access rules are switched on and correct** (Row Level Security or equivalent), including views and special admin functions. Already in [PRO-02](../procedures/PRO-02-pre-launch-security-check.md). | 🧑‍💻 |
| 9 | 🗄️ | **Long lists load in pages**, not all at once, and common searches are fast. | 🧑‍💻 |
| 11 | 🗄️ | **The app won't run out of database connections** when many people use it at once. | 🧑‍💻 |
| 10 | 🗄️ | **Two people changing the same thing at once doesn't create duplicates or overwrite each other.** | 🧑‍💻 |
| 12 | 🗄️ | **Database changes ("migrations") were tried first on a practice copy with realistic data**, never for the first time on the live database. | 🧑‍💻 |

### Going live and staying live

| # | Applies if | Check | Who |
|---|---|---|---|
| 45 | 🗄️ | **Practice and live versions use different keys and databases.** Already a rule ([POL-03](../policies/POL-03-environments-and-backups.md)): check it's really true. | 🧑‍💻 |
| 46 | 🔑 💳 | **The authorised release owner verified live destinations separately.** Login, reset, receipt and payment settings point to the intended live app. Keep practice mail in the test inbox with real delivery off. | 🧑‍💻 |
| 47 | 🌐 | **The app uses HTTPS.** The address begins with `https://`. Report any browser warning. The reviewer checks connection, cookie and security settings. | 🙋 🧑‍💻 |
| 48 | ⏰ | **Automatic jobs are protected from strangers.** Match enabled jobs to this version. Test the run count limit, time limit, alert and off switch, including queued work. For messages, verify closed test delivery and daily limits both overall and per recipient. [Try the rehearsal](../guides/mail-rehearsal.md). | 🧑‍💻 |
| 49 | 🚀 | **A test alert reached the named person.** Check error reporting and availability monitoring. Record who received the alert and when. | 🧑‍💻 |
| 50 | 🚀 | **We rehearsed recovery successfully.** On the [first launch](../guides/first-launch.md), switch off the practice app and carry on by the agreed alternative. After that, try the previous version. Check records, files and settings as applicable. Record who did what, the date and the result. | 🧑‍💻 |

## Where these live in the rest of the toolkit

These items aren't only here. Each one is also folded into the place you'd normally meet it:

| Items | Also in |
|---|---|
| 1, 3–6, 13–15, 17, 21, 22, 25, 27, 29, 32–34, 36–41, 46 | [Checklist C](C-before-you-share.md) (your part) |
| 45 | [Checklist A](A-before-you-start.md) |
| 7–50 except 13, 39–41 | [PRO-02](../procedures/PRO-02-pre-launch-security-check.md) (reviewer's part) |
| 19 | [PRO-04](../procedures/PRO-04-leaked-key-response.md), [POL-02](../policies/POL-02-access-and-secrets.md) |
| 7, 20–23, 25, 29–36 | [POL-04](../policies/POL-04-security-review-before-launch.md) (SR-7 to SR-11) |
| 12, 37, 38, 45, 49, 50 | [POL-03](../policies/POL-03-environments-and-backups.md) (EB-2, EB-3, EB-7) |
| 26–28, 48 | [POL-05](../policies/POL-05-cost-and-automation-limits.md) (CL-1, CL-2, CL-5, CL-6) |

Item 2 (consistent look) is polish and lives only here.

Source: adapted from a community "App Pre-Launch Checklist (50 Action Items)". Numbers match the original list.
