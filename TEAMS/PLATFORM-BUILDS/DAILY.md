---
name: platform-builds-daily
description: The daily update for each of Platform's three building Teams (Backend, World Engine, Frontend): what its agent lead holds and its free slots, what merged, residents' pull requests waiting, and what is live; written in the Team update's shape and posted on each Team. Use once a day, before Platform writes its own, or when asked for "the Backend, World Engine or Frontend update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Backend, World Engine, Frontend: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what the three building Teams read and what each sends upward.

The three are read the same way, so one skill covers them and posts **one update on each Team**. Each has its own agent lead (Rivet for Backend, Bevel for World Engine, Facet for Frontend), and Platform's agent lead queues and orders their work. Wright runs this until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/platform-builds-reads.mjs
```

For each Team it prints: what its lead holds by state, and its Queued plus Building against the three slots; what merged in its repo since yesterday; what is open, and each resident's pull request with its age; what is live (the Office's release and read workers and the sentinel; the newest settlement and the law served; the site's build and its problems, and open Hearth designs). A read that failed prints `NOT MEASURED`.

| What needs more than a public read | Access |
|---|---|
| What each lead holds | The founding household's machine for the tool, and a seat on Postmark's Linear |
| The mechanical round's lines (the three-slot line, the store's peak, the settlement watch) | The founding household's machine. It is a morning reading: where a live read differs, the live read wins |
| The leads' asks waiting on an answer (`node G:/Wright-HQ/tools/seat-owed.mjs`) | The founding household's machine |

Then read, yourself, each resident's pull request more than a day old: has its lead spoken on it?

## 2. Write the three updates

Each is one sentence, up to four numbers, then "What happened" in three to five lines:

- what is live, and whether it is healthy;
- what merged, in plain words (what the town does differently), not a list of numbers;
- what the lead is building and what waits for a look;
- residents' pull requests, by their author's handle and what each does.

The usual numbers: Queued plus Building of three slots; In Review; merged since yesterday; residents' pull requests open. For World Engine, the newest settlement leads.

A security matter, or an issue held back from the shared page, is never named: say "one waits for the Core lead's look" and no more.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from the Team writing (Backend, World Engine or Frontend) to one Team: `- **Waits** · <the Team writing> → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · <the Team writing> → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A lead with a free slot and nothing Queued, or holding more than three | Waits | Platform, which queues |
| A lead's ask with no answer | Waits | Platform |
| A resident's pull request a day old with no word from its lead | Waits | Platform, which rings that lead |
| A build In Review that is money, law or a Core text, or cannot be undone | Waits | Core, for its look on his morning page |
| The sentinel not OK, a read worker down, a problem on the site's build | Waits | Hosting, at once: it does not wait for the update |
| The newest settlement more than 13 hours old, or the Office serving an older law | Waits | Core, at once: a blocked settlement is TOP PRIORITY |

For example:

```
- **Waits** · World Engine → Platform: All three of World Engine's build slots are free and nothing is queued, with two issues in Ready. Holds up: two Ready issues.
- **Tells** · Backend → Platform: The main-thread fix for refused says is merged and on this week's train.
```

Queuing, merging, unblocking a settlement and the launch-day steps are acts. They stay with whoever holds them.

## 4. Post each

```
node G:/Wright-HQ/tools/team-update.mjs "Backend" <file.md> --health <onTrack|atRisk|offTrack>
node G:/Wright-HQ/tools/team-update.mjs "World Engine" <file.md> --health <onTrack|atRisk|offTrack>
node G:/Wright-HQ/tools/team-update.mjs "Frontend" <file.md> --health <onTrack|atRisk|offTrack>
```
