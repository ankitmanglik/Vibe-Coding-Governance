# Checklist C: Before anyone else uses it

Use only your authorised [practice copy and two test accounts](../guides/practice-copy.md). Use invented records. When a line doesn’t apply, record why. A missing answer or a failed check holds the release.

For **Tier 2 and 3** projects, your technical reviewer must also complete the [full security check](../procedures/PRO-02-pre-launch-security-check.md). This list is your part.

**Check the [tier](A-before-you-start.md) again.** A public page counts even if there’s nowhere to sign in. Open [Checklist E, Step 1](E-launch-checks-by-feature.md#step-1-which-items-apply-to-me) and combine Everyone, all your features and any launch checks required by your tier or traffic. Count each item once. Items below marked with a tag (🔑 logins, 💳 payments, 📎 uploads, 🤖 AI features, 👤 personal data) only apply if your app has that feature. Numbers like *(E-13)* point to the matching item in Checklist E.

## Does it work for a real person?

- [ ] **The "new user test".** As a brand-new visitor (with a fresh account, if your app has logins), go from first visit to the app's main goal without help. *(E-39)*
- [ ] **The "three screens test".** Try it on a phone, a tablet, and a computer. Nothing overlaps or gets cut off. *(E-1)*
- [ ] **Every button and link works.** No dead buttons, blank pages, or "404". *(E-4)*
- [ ] **It always tells you what's happening:** loading, nothing to show yet, something went wrong, it worked. *(E-3)*
- [ ] **The "silly inputs test".** Leave boxes empty, type letters in number boxes, paste a huge paragraph. You get a friendly message, not a crash, and what you typed is still there. *(E-5, E-40)*
- [ ] **The "impatient user test".** Double-click Submit or Pay. Save the same thing in two tabs. Nothing is duplicated or lost. *(E-41)*
- [ ] **The "keyboard only test".** Set the mouse aside. Use Tab and Shift+Tab to move, Space to tick a box, Enter to follow a link and arrow keys where needed. Can you see where you are and finish the job? *(E-6)*

## Can strangers get in, or get more than they should?

- [ ] 🔑 **Sign up, reset, log out.** I used a test inbox, checked the link opens the practice app and confirmed that used or expired links fail. After logout the Back button shows no private information. *(E-13–15)*
- [ ] **Stranger.** I closed earlier private windows, opened a fresh one and confirmed I was signed out. No private page or file showed private information, even briefly.
- [ ] **Approved list, if used.** Separately, I tried a test account left off that list. It saw nothing private. I used only the practice login and test inbox.
- [ ] **Neighbour.** Each of my two invented accounts can open its own records. Neither can open the other’s private records, files or admin pages. My reviewer checked any results I couldn’t see. *(E-17, E-33)*
- [ ] **Wrong Code.** The error gives nothing away. The reviewer confirmed the reply from the server reveals no private information.
- [ ] **Free Lunch.** In test mode, an ordinary user could not use a restricted feature or change a protected price or payout. *(E-29)*
- [ ] 💳 **The "unhappy payment test".** In the payment provider's test mode, try a card that fails, a cancellation, and a refund. Access changes correctly each time. *(E-32)*
- [ ] 🔑 💳 The authorised release owner checked the destination of live links separately. The practice copy cannot send mail to customers. *(E-46)*
- [ ] **Plain text.** Where a field should show exactly what you typed, compare your entry with the saved result. If unexpected formatting appears, ask the reviewer to check how it is displayed. *(E-21)*
- [ ] 📎 **The "wrong file test".** Try uploading a huge file and a file of the wrong type. Both are refused politely. *(E-22)*
- [ ] 🤖 **The "nosy AI test".** Logged in as B, ask the app's AI to show you A's data or do an admin task. It refuses. *(E-25)*
- [ ] 🔑 **The "two devices test".** Log in as A on one device and B on another. B never sees A's name or data, even briefly. *(E-34)*

## Are secrets hidden?

- [ ] I checked where each service keeps its secrets. Never display a password, key or token value. Check the rules behind any deliberately public key.
- [ ] I asked, “From the approved design and the reviewer’s summary, could a secret reach a browser? What still needs checking?” No raw logs, keys or secret files went to the AI.
- [ ] At Tier 2 or 3 the reviewer used an approved scanner on the project and its history and checked what the scanner missed. Any exposure went straight to [PRO-04](../procedures/PRO-04-leaked-key-response.md).

## Can it run away?

- [ ] I compared the jobs enabled for this version with the list we reviewed. Each automatic job has a maximum run count, a maximum run time and a tested way to stop it. We checked queued work and who receives the failure alert.
- [ ] I used a closed test inbox with real delivery disabled. I verified the daily limit for each recipient and the overall daily limit separately. We tried a delayed reply and verified that the first message was not sent twice. [Rehearse it](../guides/mail-rehearsal.md).
- [ ] Every paid service has alerts and a hard cap or an approved, tested cut-off. I know how to stop it. *(E-27)*

## Can we recover?

- [ ] **The latest version is saved and backed up** outside my laptop.
- [ ] We successfully restored a backup in a protected, separate copy. We verified the latest expected record and opened a restored sample upload where applicable. We kept a dated record. *(E-37, E-38)*
- [ ] 📎 **Uploaded files are backed up too.** They're usually stored separately from the database. *(E-37)*
- [ ] 👤 **I've written down how long I keep people's data**, and how I'd delete one person's records **and** files if they asked. *(E-36)*

## Sign-off

- [ ] **Tier 0.** Nobody else uses it. I’ll take the quiz again before sharing.
- [ ] **Tier 1 and above.** I’ve finished the applicable checks, registered the project and told my manager.
- [ ] **Tiers 2 and 3.** The reviewer signed [the check for this version](../procedures/PRO-02-pre-launch-security-check.md). Every applicable check passed. We recorded reasons for the others, successfully rehearsed recovery and checked that the test alert reached a named person. On a [first launch](../guides/first-launch.md), we practised running the service without the app. On later releases we tried the previous version.
- [ ] **Tier 3.** The engineering owner checked the rehearsal and alert, approved this exact release and takes charge of it.

Record who will finish each open item and when you’ll check again. A signed report can say **Hold**. See the [completed example](../sample-policies/forms/Release-example.md).

Complete the [release record](../sample-policies/forms/Release-record.md). A booking form taking deposits is Tier 3. A reviewer’s signature alone leaves it on hold.
