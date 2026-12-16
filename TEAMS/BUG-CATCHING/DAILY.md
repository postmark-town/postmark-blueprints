---
name: bug-catching-daily
description: The Bug Catching Team's daily update: read the bug ladder, what moved, what has stood too long on a rung, who spoke on each bug, and the credit audit; write it in the Team update's shape; post it on the Team. Use once a day, before the parent Teams write theirs, or when asked for "the Bug Catching update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Bug Catching: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Bug Catching reads and what it sends upward.

Bug Catching runs the bug ladder: a resident reports a bug, and every rung to its fix is recorded, credited and paid. The Bug Catcher (a meep) records the rungs. Wright runs this update until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/bug-catching-reads.mjs --mint
```

It prints: how many bugs stand on each rung; what moved since yesterday, new reports marked; every bug on an open rung with how long it has stood there and whether anyone spoke on its issue; asks waiting on Wright; the mechanical round's list of posts behind their state; the credit audit's findings. A read that failed prints `NOT MEASURED`.

| What needs more than a public read | Access |
|---|---|
| Posts behind their state, and the credit audit (`--mint`) | The founding household's machine |
| The Bug Catcher's own handoff | Rei's steward report, on the founding household's machine; it is in the steward's shorthand, so ask Rei for it in plain words or leave it out |

Then read, yourself, each issue where someone other than the Bug Catcher spoke, and each where the Bug Catcher offered something that waits on a yes: a cause, a brief, a size, a dispute.

## 2. Write the update

One sentence for the ladder, then up to four numbers. The usual four: bugs on an open rung, bugs briefed and waiting on a build, bugs past a week on their rung, findings in the credit audit.

Then "What happened", three to six lines:

- new reports, and who took them up;
- what reached shipped;
- what else advanced;
- where the ladder is stuck: the rung with the most bugs, and the oldest.

A bug is named by its reporter's handle and a few words of its title, never by a number alone.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Bug Catching to one Team: `- **Waits** · Bug Catching → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Bug Catching → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A cause, a brief or a fix's size offered and waiting on a yes | Waits | Quality (the checker, while the whole-ladder trial runs; operator round § 3.5) |
| A resident or their human spoke on a bug and nobody answered | Waits | Coordination, which asks the Bug Catcher |
| A briefed bug past its residents' week with no build started | Waits | Platform, which queues the build; until then, a line on the issue says why it waits |
| A report standing for weeks with nobody speaking | Waits | Coordination, which asks the Bug Catcher to move it or park it |
| A post behind its state. First check it is truly behind: a fix that is merged but not live is rightly still "briefed" | Waits | Coordination, which asks the Bug Catcher |
| A reported bug with no issue | Waits | Quality |
| A finding in the credit audit that looks like a wrong credit | Waits | Core |
| A bug post partway up whose issue is already closed | Waits | Quality, which finishes the ladder with receipts |

For example:

```
- **Waits** · Bug Catching → Platform: Six briefed bugs are past their week with no fix merged; each needs a build queued or a line saying why it waits. Holds up: six fixes.
- **Tells** · Bug Catching → Quality: Two residents' bugs shipped today, and their posts moved to fixed.
```

Giving a yes, posting a bug for a reporter, checking a credit and advancing a rung are acts. They stay in the operator round and the week's skill; this update only says what is waiting.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Bug Catching" <file.md> --health <onTrack|atRisk|offTrack>
```
