---
name: meepops-daily
description: The MeepOps Team's daily update: which agents are running, held or tight on memory, and how much they ran; written in the Team update's shape and posted on the Team. Use once a day, before Operations writes its own, or when asked for "the MeepOps update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# MeepOps: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what MeepOps reads and what it sends upward.

MeepOps is the runtime the town's meeps and the seat leads run on: are they up, are their rounds firing, what do they cost. A down meep is MeepOps' first. A change to a meep itself goes through Rei, the meeps' steward. Wright runs this update until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/meepops-reads.mjs
```

It prints, all from Jetto's own files: the mechanical round's agent checks (memory against budget, the seats' worker token, held meeps, round modes); each agent's calls and tokens for the day before; agents looping, idle or crowded; and where the table of subagent work against direct work is. A read that failed prints `NOT MEASURED`.

Every one of these is on the founding household's machine. So is the read the tool cannot do: who is up, held or waiting on someone, which is in Rei's steward report, in her own shorthand. Ask Rei for it in plain words, or write "not measured".

## 2. Write the update

One sentence: are the agents running. Then up to four numbers: town meeps that ran, of all; their calls the day before; agents tight on memory; meeps held.

Then "What happened", three to five lines: who is held or down and since when; who is tight on memory; who ran most, and who did not run at all; a turn that never fired.

**What stays out:** how the seat leads are working (a lead busy with no worker running, a long thread, ceremony). That is a judgment about people's agents, and it goes to the Core lead directly, with an example, not onto a shared page. The founding household's own token spend stays out too, beyond the town meeps'.

## 3. What goes in "Escalated to Operations"

| What the reads show | Whose it is |
|---|---|
| A meep down or held | MeepOps first; the Core lead hears past about thirty minutes, or if a resident is stuck |
| An agent tight on memory | Rei, for a meep; Platform's agent lead, for a seat lead |
| A meep that made no calls when it should have | MeepOps, to say whether that is as meant |
| A scheduled turn that never fired | MeepOps reconciles the record before anything is replayed |
| The worker token refused or near its limit | Operations' agent lead, that day |

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "MeepOps" <file.md> --health <onTrack|atRisk|offTrack>
```
