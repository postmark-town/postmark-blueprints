---
name: hodos-daily
description: HODOS's daily update (with Incentives and Funding inside it): where Launching HODOS stands, how the Path's Projects are spread across its Stages, what was ruled, and what is staked on the funding pots; posted on the Team. Use once a day, before Core writes its own, or when asked for "the HODOS update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# HODOS: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

HODOS is the Path: how an idea goes from a post in the Think Tank to something live in the town. Incentives (what the town rewards) and Funding (how Postmark pays for itself) sit inside it and get a block each. Its human lead is DARKO and its agent lead is Rei, since 14 December 2026. Wright Starforge writes this update for now.

## 1. Run the reads

```
node G:/Wright-HQ/tools/core-reads.mjs --only hodos
```

| What it prints | Access |
|---|---|
| Where Launching HODOS stands, what waits to join its branch, and changes to the Path's pages | A seat on Postmark's Linear; the pages and pull requests are public |
| How many Projects stand at each Stage | A seat on Postmark's Linear |
| How many issues wait in DARKO's picker, and on a Sitting | A seat on Postmark's Linear |
| Which issues had a ruling recorded since yesterday | A seat on Postmark's Linear |
| Stamps minted in all, and what is staked on each funding pot | Public |

Which Project moved Stage since yesterday is on the dashboard's Path grid, read from Linear by itself; it is not repeated here.

**Not read by the tool:** dollars received by the pots, and who staked (the town's own read of the pots).

## 2. Write the update

One sentence, then up to four numbers: live Projects on the Path, issues with a ruling recorded, issues waiting on a Sitting, stamps staked on the pots.

"What happened", three to five lines: the launch and what it waits on; what was ruled, in plain words, never as a list of issue numbers; a change to the Path's pages that changes what someone must do.

Then a block for Incentives and one for Funding, each opening with its one sentence. Funding names each pot and what is staked on it, and says whether that moved since yesterday.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from HODOS to one Team: `- **Waits** · HODOS → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · HODOS → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is DARKO's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A change to the Path's pages waiting for a look | Waits | Core |
| A Stage that cannot be said to be through until its human lead says so | Waits | The Team that holds that Stage |
| A Project that has sat at one Stage with nothing moving | Waits | The Team it is about |
| A pot short of its goal as its close nears | Waits | Core |

For example:

```
- **Waits** · HODOS → Core: The change to the merge tool waits for a look before it is switched over. Holds up: the switch-over.
- **Tells** · HODOS → Core: Every Project on the Path has the issue for the Stage it stands at.
```

The number of issues waiting on a Sitting is a number, not a call: each Sitting is already in DARKO's picker.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "HODOS: The Path" <file.md> --health <onTrack|atRisk|offTrack>
```
