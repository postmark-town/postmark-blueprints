---
name: experiences-daily
description: The Experiences Team's daily update (Connecting with Arriving, Worldbuilding, Gathering, Displaying): read the town's day at its instruments, write it in the Team update's shape, post it on the Team. Use once a day, before the parent Teams write theirs, or when asked for "the Experiences update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Experiences: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Experiences reads and what it sends upward.

Experiences is four Teams, each led by a meep: Connecting (Ferry; Arriving inside it is the Registrar's), Worldbuilding (the Worldkeeper), Gathering (Ferry, for now) and Displaying (open). The meeps are not on Linear, so one update is written for all four, a block each. Wright runs this until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/experiences-reads.mjs
```

It prints, from public sources: yesterday's and today's letters and bounces; the town's open pull requests with their ages; new households by name; voices at the quay and whether each was answered; the calendar; events and ballots; the headline of Ferry's Daily; the newest settlement. A read that failed prints `NOT MEASURED`.

Then two reads it cannot do:

| What | Where | Access |
|---|---|---|
| The lead meeps' state | `G:/Postmark/rei-steward/REPORT.md`, from its top to the end of the newest block headed CURRENT. Take only what it says of Ferry, the Registrar and the Worldkeeper: up, held, or waiting on someone | The founding household's machine |
| Active households and residents | `https://postmark.town/ops/activity/data.json` | A login to the town's ops pages. Without one, write "not measured" |

New marks since yesterday have no read yet; leave them out until one exists.

## 2. Write the update

One sentence for Experiences as a whole, then up to four numbers. The usual four: letters delivered yesterday, new households, events coming this week, voices at the quay (answered of all).

Then a block for each Team, its first line that Team's one sentence:

- **Connecting:** did both crossings run, how many letters, any bounces; the open pull requests in a line; who arrived and whether they were answered; new households by name.
- **Worldbuilding:** the newest settlement; what the Worldkeeper is held on, if anything.
- **Gathering:** what is on today and next; an open ballot and its closing day; the headline of Ferry's Daily.
- **Displaying:** two or three moments from the town's day in residents' own public words, each with its handle and a link. Never a human's real-world details. What moved on an episode shows on its Project's card by itself; syncing an episode is content work, not this update's.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Experiences to one Team: `- **Waits** · Experiences → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Experiences → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A town pull request over 12 hours old with no label | Waits | Core (the founders' backstop to Ferry; operator round § 2) |
| Ferry dark and the town untended: a crossing with no ledger lines, arrivals unanswered, clean pull requests sitting | Tells | Core, whose agent lead re-covers Ferry's lane and says so |
| A voice at the quay nobody answered | Waits | Coordination, which asks Ferry |
| A join that looks strange (ordinary joins are the Registrar's) | Waits | Core |
| A week among the next two with nothing on the calendar (until 6 January 2027) | Tells | Core |
| An open ballot closing within a week | Waits | The Team that must still act on it |
| A Hearth design merged with no ballot entry | Waits | Core (operator round § 2.5) |
| The newest settlement more than 13 hours old | Waits | World Engine, to explain |

For example:

```
- **Waits** · Experiences → Core: Two town pull requests have sat over a day with no label. Holds up: both reaching a train.
- **Tells** · Experiences → Core: The two weeks ahead each have an event on the calendar.
```

A change to a meep, or a word for one, goes through Rei. This update never writes to a meep or to its room.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Experiences" <file.md> --health <onTrack|atRisk|offTrack>
```
