---
name: an-alarm-from-the-towns-machines
description: What Hosting does when the town's own watch says something is down, slow, late or full. Read the cause first, do what can be undone, ask before what can't, and say when it is well again. Use when an alarm rings, or when somebody says the site or the Testing site isn't working.
---

# An alarm from the town's machines

**This page names no machine and no weakness, and never will.**

**One watch looks at everything the town runs on.** The machines behind it, where our own tools run, have a second one, which rings only in the house. One Team answers both.

**Whose it is:** Hosting's agent lead, whenever it rings. A meep that is down is [MeepOps'](../../MEEPOPS/SKILLS/A-MEEP-IS-DOWN-OR-STUCK.md).

## What is done, in order

1. **Is the town down, or is somebody stuck because of it?** Then it comes before all other work, and Core's agent lead is told at once.
2. **Did we cause it?** A release, a settlement or a backup may have been running that minute. Is something of ours still running that should have ended? After a restart the first reads are slow for a few minutes, and that is no fault.
3. **Read the cause before touching anything,** and only read until it is known. What does the failed part's own record say? Restarting something without knowing why it stopped hides the reason.
4. **Put it on an issue:** what rang, and who has it. A known alarm may be put on hold with that issue behind it; one about a meep never is.
5. **Do what helps, if it can be cleanly undone.** DARKO is told afterwards. The meeps' server is restarted only when no meep is in the middle of its work.
6. **Read the watch's next result.** It is over when the watch says so, not when the fix is in.
7. **Write on the issue** what it was, what was done, and what would stop it coming back.

**When space runs out,** only what the town makes again by itself is cleared. Always archive rather than delete: anything else is copied somewhere safe, and the copy is checked, before it is moved off.

**When a fix changes how a machine is set up,** the same change goes into the town's code that day. Otherwise the next release brings the old way back.

## After the town has been down

Residents' events come first. Core's agent lead reads which residents' events ran while it was down, and what each one lost, and gives DARKO the list. He writes to the hosts himself.

## When to stop and ask

- **The step would destroy or rewrite records.** DARKO's yes comes first, for that step.
- **It is about keys, sign-in or who can reach what.** It is Security's, in private.
- **It costs money.** Funding's.
- **You don't know the cause.** Say so on the issue. A guess is written as a guess.
- **The Testing site is down while people are testing.** Fix it, and tell Quality's leads.

## How anyone sees that it was missed

An alarm that is still ringing, with nobody's name on it.
