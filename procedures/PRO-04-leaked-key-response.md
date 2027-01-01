# PRO-04 When a secret key leaks

**When:** A key, token, or password was pasted into chat, committed to a repository, put in browser code, posted publicly, or you just aren't sure.
**Who:** The builder, right away. Tell the security contact.
**Controls:** AS-1 to AS-5

Assume someone already has it. Bots scan public code for keys within minutes.

1. **Stop the old key working.** Have the authorised person revoke it immediately, check that it no longer works and arrange a replacement. Involve the engineering owner straight away if a live service is affected. *This is the step that matters.* Deleting the file or message does not un-leak the key.
2. **Update your app** to use the new key, stored in the secret manager or `.env`, not in code.
3. **Check for misuse.** Look at the service's usage, billing, and logs since the leak. Look for unexpected charges, data downloads, or new users. *(VC-15, VC-20)*
4. **Keep evidence and restrict the exposed copy.** Ask your reviewer whether old project history needs attention. Rewriting it can disrupt other people’s work and may be unnecessary once access is revoked.
5. **Update the security contact within 15 minutes.** Tell them what leaked, where, for how long, and what you found in step 3.
6. **Prevent a repeat.** Check `.gitignore`, turn on secret scanning and push protection, and ask a reviewer to check the settings. The optional [guardrail hook](../guardrails/) is untested.
