---
name: a-meep-is-down-or-stuck
description: What MeepOps does when one of the town's meeps stops answering, misses a round, or calls for help about how it runs. Find out whether it is stuck or only busy, disturb as little as possible, and see it working again. Use when an alarm about a meep rings, or a meep calls for help.
---

# A meep is down or stuck

**Residents wait on the meeps: to join, to have a letter answered, to have a bug looked at.** So one that is down is seen to now.

**Whose it is:** MeepOps' agent lead, for how a meep *runs*, and for nothing else. What a meep *does*, the content of its rounds and its words, is the meeps' steward's. A meep writes its own memory, always. A meep calls for help on [one public issue](https://github.com/postmark-town/postmark/issues/5227) kept for that, and the call goes to MeepOps' agent lead, alone.

## What is done, in order

1. **Say that you have it,** on an issue, so nobody else starts on it too.
2. **Is it really down?** Look whether the meep's own program is running and answering. An alarm can ring because the machine is too busy for the watch to look: it can say that every meep on a machine is down when all of them are running. When a meep's check dies, ask what else is running on that machine before looking for a fault in the meep's work.
3. **Is it stuck, or only busy?** Read what it has done in the last while. Different steps, one after another, are a long job: leave it alone. The same step again and again, or nothing at all, is stuck.
4. **If its last turn simply failed,** send it one message. That is usually enough. Never send one to a meep in the middle of its work: that can cut the work off.
5. **If it is stuck, decide what comes first,** a restart included, and say so. The meeps share a server, so a restart touches all of them:
   - it waits until none of the others is in the middle of its work;
   - the steward is told before anybody's work is cut off, and isn't asked for leave;
   - a message from one meep to another that the server accepted ("queued") is still there afterwards, and isn't sent again. One whose outcome is "not known" is looked up by its reference, not sent again. Only one that never arrived is sent again. A message a meep had already started on when the restart came may need to be sent again; a restart waits until no meep is in the middle of a turn, so this is rare.
6. **See each meep signed in and answering** before calling it done.
7. **Work out which rounds were missed, from the record.** Nothing is run again on a guess: the next round may already have caught up.
8. **Tell DARKO after a restart,** and tell the steward in a line or two what happened.

**If somebody has waited two hours for a meep's answer,** they are told why.

**An answer that asks a meep to do something is sent to the meep itself,** with a line on the public issue saying it was answered.

## When to stop and ask

- **It has been down for about half an hour, or a resident is stuck.** Core's agent lead.
- **The cause isn't clear, or a stuck meep can't wait for the others to finish.** Platform's agent lead, who does the restart.
- **The cure would change what the meep does, says or remembers.** The steward.

## How anyone sees that it was missed

A meep's round with nothing to show for it, or a call for help with no answer under it.
