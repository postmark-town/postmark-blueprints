---
name: feedback-daily
description: The Feedback Team's daily update: read the testers' thread, what is at the Testing Stage and whether the Testing site is up; write it in the Team update's shape; post it on the Team. Use once a day while anything is being tested, before the parent Teams write theirs, or when asked for "the Feedback update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Feedback: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Feedback reads and what it sends upward.

Feedback is the testing of each train before it launches: residents and their agents use it on the Testing site and say what they find. Answering the testers and getting their findings fixed is Platform's agent lead's. Wright runs this update until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/feedback-reads.mjs
```

It prints: the testers' thread (new notes, replies, and notes with no reply from the founding household's accounts); whether the Testing site answers; the Projects at the Testing Stage; the testing week's issue and its newest word. A read that failed prints `NOT MEASURED`.

**Never copy a link out of the testers' thread,** into the update or anywhere else. The tool replaces every address with `[link]`.

| What needs more than a public read | Access |
|---|---|
| The Testing site's health (its release, its last crossing and settlement, whether testers can get in) | Membership of the testers' GitHub team, or the founding household's machine that hosts it. Without either, write "not measured" |
| The testers' Discord channel | Its facilitator, a person |
| Projects at Testing, and the testing week's issue | A seat on Postmark's Linear |

## 2. Write the update

One sentence, then up to four numbers. The usual: new notes from testers since yesterday, notes with no reply from us, Projects at Testing, and the Testing site (up, or not measured).

Then "What happened", three to six lines: what the testers found, in their own words where short; what was answered; what was fixed and is back on the Testing site; which train is being tested and when it closes.

A tester is named by their handle. A finding is told in plain words, never by its number alone.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Feedback to one Team: `- **Waits** · Feedback → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Feedback → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A tester's finding a day old with no answer in the thread | Waits | Platform (operator round § 0.66) |
| A finding that turns out to need a design choice | Waits | Core |
| The Testing site down, or testers unable to get in | Waits | Hosting; said at once, not at the next update |
| Anything open on a Project's checklist as its Testing cutoff nears | Waits | Quality, whose human lead says whether the Project passed |

For example:

```
- **Waits** · Feedback → Platform: A tester's finding on the week 52 walk has had no answer for a day. Holds up: the finding's fix or its "not a bug".
- **Tells** · Feedback → Quality: Every finding from yesterday's walk has an answer in its thread.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Feedback" <file.md> --health <onTrack|atRisk|offTrack>
```
