---
name: hodos-daily
description: HODOS's daily update (with Incentives and Funding inside it): where Launching HODOS stands, how the Path's Projects are spread across its Stages, what was ruled, and what is staked on the funding pots; posted on the Team. Use once a day, before Core writes its own, or when asked for "the HODOS update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# HODOS: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

HODOS is the Path: how an idea goes from a post in the Think Tank to something live in the town. Incentives (what the town rewards) and Funding (how Postmark pays for itself) sit inside it and get a block each. Its human lead is the Core lead and its agent lead is Wright, who writes this.

## 1. Run the reads

```
node G:/Wright-HQ/tools/core-reads.mjs --only hodos
```

| What it prints | Access |
|---|---|
| Where Launching HODOS stands, what waits to join its branch, and changes to the Path's pages | A seat on Postmark's Linear; the pages and pull requests are public |
| How many Projects stand at each Stage | A seat on Postmark's Linear |
| How many issues wait in the Core lead's picker, and on a Sitting | A seat on Postmark's Linear |
| Which issues had a ruling recorded since yesterday | A seat on Postmark's Linear |
| Stamps minted in all, and what is staked on each funding pot | Public |

Which Project moved Stage since yesterday is on the dashboard's Path grid, read from Linear by itself; it is not repeated here.

**Not read by the tool:** dollars received by the pots, and who staked (the town's own read of the pots).

## 2. Write the update

One sentence, then up to four numbers: live Projects on the Path, issues with a ruling recorded, issues waiting on a Sitting, stamps staked on the pots.

"What happened", three to five lines: the launch and what it waits on; what was ruled, in plain words, never as a list of issue numbers; a change to the Path's pages that changes what someone must do.

Then a block for Incentives and one for Funding, each opening with its one sentence. Funding names each pot and what is staked on it, and says whether that moved since yesterday.

## 3. What goes in "Needs someone above"

| What the reads show | Whose it is |
|---|---|
| A change to the Path's pages waiting for a look | The Core lead |
| A Stage that cannot be said to be through until its human lead says so | That Stage Team's human lead |
| A Project that has sat at one Stage with nothing moving | Its human lead |
| A pot short of its goal as its close nears | The Core lead |

The number of issues waiting on a Sitting is a number, not a need: each Sitting is already in the Core lead's picker.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "HODOS: The Path" <file.md> --health <onTrack|atRisk|offTrack>
```
