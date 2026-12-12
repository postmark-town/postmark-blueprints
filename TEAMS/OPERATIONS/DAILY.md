---
name: operations-daily
description: Operations' daily update, written from the updates of the Teams under it (Shipping, Hosting, MeepOps) and from the mechanical round as a whole; posted on the Team. Use once a day, after its three Teams have posted and before Platform writes its own, or when asked for "the Operations update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Operations: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first, and its section "A parent Team": this page only says what is particular to Operations.

Operations builds, ships and runs the Platform. The Teams under it are Shipping, Hosting and MeepOps; its own update goes up to Platform. Wright runs this until Darko places it.

## 1. Read

```
node G:/Wright-HQ/tools/team-children.mjs "Operations"
node G:/Wright-HQ/tools/operations-reads.mjs
```

The first prints the three Teams' updates and sorts what they need. The second is Operations' one source of its own:

| What | Why it is Operations' | Access |
|---|---|---|
| The mechanical round as a whole: whether it ran, how old it is, how many checks it flagged | One runner feeds all three Teams, so none of them can say whether it ran | The founding household's machine |

The round is a reading from the hour it ran. Where a Team's live read differs from it, the live read wins, and the difference is sent down to that Team.

## 2. What Operations settles

Needs addressed to Operations' agent lead. The usual ones:

- a source one of its Teams could not read (the Testing site, an agent's log): Operations finds the way to read it and writes it into that Team's page;
- an agent that did not run: Operations says whether that was meant;
- a check in the mechanical round that is not ok and belongs to no one Team;
- the mechanical round itself missing or stale: said that day, to whoever keeps the runner.

Each is written in the update as "Taken by Operations", with what is being done. One still open the next day is said again.

## 3. What it carries up

Everything else, unchanged, opening "From Shipping:", "From Hosting:" or "From MeepOps:". Most are addressed to Platform's agent lead, to Rei as the meeps' steward, or to the Core lead.

## 4. Write the update

- One sentence: is everything merged live, is the town up, are the agents running.
- Up to four numbers: one from each Team, and the mechanical round's count of flagged checks.
- "What happened": one line for each Team, one for the mechanical round, one for what Operations has taken.

## 5. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Operations" <file.md> --health <onTrack|atRisk|offTrack>
```
