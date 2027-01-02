# POL-05 Cost and automation limits

**Purpose:** Stop automations and AI agents from running away with money, messages, or time.

A job can run again because a reply arrived late. Decide how many attempts it gets, how to check for a duplicate and who hears when it stops. VC-11 describes an eleven-day loop. The reported costs do not reconcile.

## CL-1 Hard budget caps

- **Set the hard limit before use.** Write down what stops, at what amount and how you checked. If the service has no hard cap, approve and test a separate cut-off before use. If neither is possible, leave the service out.
- **What happens at zero?** A prepaid account may buy more credit automatically or let charges run on while it catches up. Check the provider’s terms and your settings. Prepayment alone is no guarantee.
- Alerts go to a person who will actually read them, at 50% and 80% of the cap.
- The owner knows how to cut off each service in an emergency (disable the key, pause the account) and has written it down. *(E-27)*

## CL-2 Limits and a kill switch on every automation

- Give every scheduled job, agent and loop a maximum count of runs or steps, a maximum run time, a failure alert to a named person and a tested off switch. Compare the jobs actually enabled for this version with the list you reviewed. *(VC-11, VC-28)*
- Multi-agent setups (one AI checking another) must log each round and stop after a fixed number of rounds without progress.
- Scheduled jobs and background tasks can't be started by strangers, and failed runs are retried a limited number of times or reported to a person. *(E-48)*

## CL-3 Test mode and caps for anything that sends messages

- Use the email or SMS provider's test/sandbox mode until the feature is reviewed. *(VC-28)*
- Set and test two daily sending caps, one per recipient and one overall. With only a total cap, every message could go to one inbox. [Try both with invented recipients](../guides/mail-rehearsal.md).
- Never test bulk sending against a real mailing list.

## CL-4 A stop button that really works

- Agree how to stop the service and any queued work. Test the off switch safely with invented data.
- Verify at the service itself. Closing a laptop may leave work running elsewhere. [Raise the alarm immediately](../procedures/PRO-03-ai-damage-incident-response.md) and update the contact within 15 minutes.

## CL-5 Per-user limits on anything that costs money

- Apps with logins or AI features limit how many requests each user (and each IP address) can make, and set usage quotas for anything charged per use. One user or bot must not be able to run up the bill. *(E-26)*

## CL-6 Calls to other services give up gracefully

- Every call to an outside service (AI model, payment, email) has a timeout and a limit on total attempts, including the first. Three attempts mean the first try and two retries. A late answer does not tell you whether the action happened. Check first. If you cannot tell, pause the affected work and alert a person instead of risking a duplicate. Unlimited retries are a runaway loop. *(E-28)*
