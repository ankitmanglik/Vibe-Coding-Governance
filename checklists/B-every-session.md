# Checklist B: Every session

Use this each time you sit down to build. First session or a new connection? Check the first two parts of [Checklist A](A-before-you-start.md) before the tool changes anything.

## At the start

- [ ] I know [which copy I’m in](../guides/practice-copy.md). I’ve checked every new connection with the person who set it up, including where it sends information and whose account it uses. If this is the first build I will save the first working version before making another change.

- [ ] **If a working version exists, I have a save point for it.**
  *In Git this is a "commit". On app builders it may be called a "version" or "checkpoint".*
- [ ] **I know the ONE thing I want to get done this session.**
  *Small goals work. "Add a contact form" is good. "Make the app better" is not.*
- [ ] **I'm starting a fresh chat** (or I've reminded the AI of the project rules).
  *Why: in long chats, AIs can forget the rules you gave them. (VC-10)*
- [ ] **I know how to stop the AI** right now if I need to.

## While you work

Every time the AI asks to run something, ask yourself:

| If the AI wants to... | Do this |
|---|---|
| Delete, move, or "clean up" files | ❌ **Stop. Ask it to list exactly what will be affected first.** |
| Touch a database, "reset", or "migrate" | ❌ **Stop. Is this the practice copy? If unsure, say no.** |
| Send emails or messages | Stop. Real delivery must be disabled. Check the exact recipients and the batch size before approving a test with invented accounts. |
| Install something | Check the exact name and publisher against the official source. Ask for help if unsure. |
| Read a password or secret key | Stop. Leave the file closed. Ask a reviewer to check it privately. |
| Change one or two files for your request | Check which files and why. A single change to a login rule matters. |

And:

- [ ] **One change at a time.** Ask → check it works → save a checkpoint → next.
- [ ] **When the AI says "done" or "fixed", I checked it myself.**
  *Why: One builder reported that the AI saw no problem with a welcome email sent 1,832 times. (VC-28)*
- [ ] **If the same problem comes back three times, I stop and ask a person.**

## At the end

- [ ] **Everything still works** (I tried the main things on my "done means" list).
- [ ] I read the draft handover note, corrected it and approved it before saving it above the earlier notes.
- [ ] **I’ve saved a final checkpoint** with a short note of what changed.
- [ ] **My work is backed up somewhere other than my laptop** (for example, pushed to GitHub).
