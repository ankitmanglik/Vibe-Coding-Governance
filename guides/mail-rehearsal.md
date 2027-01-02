# Did it go out?

A service has accepted your message. Before it can tell your app, the connection drops. What happens next?

Try this with your reviewer on a separate copy of the version you intend to release. Use two invented recipients. The person who set up the connection should show you the test account, the test inbox and the setting that prevents delivery to real people. If you can’t establish all three, stop. Keep the test list invented even if delivery is disabled.

## One message, one missing reply

1. Have the reviewer arrange a delayed answer in the closed test service. Send one invented statement to the first test recipient.
2. Before another attempt, check whether the service accepted the first one. If the result is uncertain, pause that item and tell the person responsible. The second statement can wait.
3. Count what reached the test inbox. Compare it with the job record. One statement should appear once. A blank screen tells you very little.
4. Now try a harmless failure where you know nothing was accepted. Check how long each call waits and the total number of attempts, including the first. Check that the job stops at its limit and the alert reaches the person named on the sheet.

## Two different ceilings

Agree small temporary limits in the test service. Record them. Use different invented statements so that duplicate detection cannot hide a missing limit.

- Reach the daily limit for one recipient while the total is still below its ceiling. Verify that the next statement for that recipient is held. Check that the other test recipient can still receive one.
- In a separate test, reach the overall limit while one recipient still has room. Verify that nothing further goes out to either.
- Stop a run with work waiting. Check the service and the queue before restarting. Make sure a restart cannot send something that was already delivered.

## What the reviewer needs

Compare the list of automatic jobs with what is enabled for this version, including scheduled work set up outside the code. Record each job’s owner, count limit, time limit, off switch and alert recipient. Test the count and time limits separately so the first one reached cannot conceal a missing second limit.

Keep the dated results with the [release record](../sample-policies/forms/Release-record.md). The authorised person checks the actual destinations and agreed limits separately before opening access. Keep test settings out of the live service. Never send a real message to find out where a test will land.

If a real message gets out, use [Checklist D](../checklists/D-something-went-wrong.md) immediately. If a check is still open, hold the affected release. The [reviewer’s checks](../procedures/PRO-02-pre-launch-security-check.md) and [cost and automation policy](../policies/POL-05-cost-and-automation-limits.md) cover the decision.
