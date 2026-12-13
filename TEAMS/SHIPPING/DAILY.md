---
name: shipping-daily
description: The Shipping Team's daily update: what is live, what main holds that is not live yet, each train against main, and every open pull request that needs an answer; written in the Team update's shape and posted on the Team. Use once a day, before Operations writes its own, or when asked for "the Shipping update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Shipping: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Shipping reads and what it sends upward.

Shipping is how a change reaches the live town: the weekly trains, the twice-daily cut for repairs, and every pull request on the way. Wright runs this update until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/shipping-reads.mjs
```

It prints: what the Office and the site are running, and how many commits main holds that are not live yet; how far each of the three newest trains is behind main; the pull-request ledger's count, the pull requests aimed at a train and still unmerged, and those that need an answer; the mechanical round's three shipping checks (the fix cut, the build pool, the sandbox seed). A read that failed prints `NOT MEASURED`.

| What needs more than a public read | Access |
|---|---|
| The pull-request ledger | The founding household's machine for the tool, and a seat on Postmark's Linear |
| The mechanical round's checks | The founding household's machine |
| CI on each train's tip, and the launch's own steps | The week's issue on Linear, and its ship folder on the founding household's machine |

## 2. Write the update

One sentence, then up to four numbers. The usual four: commits on main not yet live; commits the trains lack from main; open pull requests; pull requests needing an answer.

Then "What happened", three to five lines: whether everything merged is live; whether the trains are level; what is aimed at a train and not yet in; the day's launch or cut, if there was one, and what it carried.

## 3. What goes in "Escalated to Operations"

| What the reads show | Whose it is |
|---|---|
| Main ahead of what is live for more than twelve hours | Operations' agent lead: a cut is owed |
| A train behind main | Operations' agent lead merges "train takes main" that day |
| A pull request with no issue behind it, or whose issue is already closed | Its author; Platform's agent lead for Platform's |
| A pull request quiet three days while its issue is active | Its holder |
| A pull request aimed at a train and unmerged as its cutoff nears | The Project's human lead says whether it is ready |
| A check in the mechanical round that is not ok | Operations' agent lead |

Merging, cutting, tagging and the launch-day steps are acts. They stay with whoever holds them; a launch goes on the Core lead's go.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Shipping" <file.md> --health <onTrack|atRisk|offTrack>
```
