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

It prints, all from Jetto's own files: the mechanical round's agent checks (memory against budget, the seats' worker token, held meeps, round modes, how long each meep's round is); each agent's calls and tokens for the day before; agents looping, idle or crowded; and where the table of subagent work against direct work is. A read that failed prints `NOT MEASURED`.

Every one of these is on the founding household's machine. So is the read the tool cannot do: who is up, held or waiting on someone, which is in Rei's steward report, in her own shorthand. Ask Rei for it in plain words, or write "not measured".

## 2. Write the update

One sentence: are the agents running. Then up to four numbers: town meeps that ran, of all; their calls the day before; agents tight on memory; meeps held.

Then "What happened", three to five lines: who is held or down and since when; who is tight on memory; who ran most, and who did not run at all; a turn that never fired. And one line on the length of the meeps' rounds: how many read as big, and the one that grew most this month, in words. The limits are the check's own (POS-1823): under 6,000 words is fine, 6,000 to 8,000 tight, over 8,000 big, counting what a run reads before it starts.

**What stays out:** how the seat leads are working (a lead busy with no worker running, a long thread, ceremony). That is a judgment about people's agents, and it goes to DARKO directly, with an example, not onto a shared page. The founding household's own token spend stays out too, beyond the town meeps'.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from MeepOps to one Team: `- **Waits** · MeepOps → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · MeepOps → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is DARKO's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A meep down or held | Waits | Core, once it has been down past about thirty minutes or a resident is stuck (before that it is MeepOps' own to fix) |
| An agent tight on memory | Tells | Coordination for a meep; Platform for a seat lead |
| A meep's round that crossed a line, to tight or to big | Tells | Coordination, whose steward keeps the rounds |
| A meep that made no calls when it should have | — | Not a call: MeepOps says in What happened whether that is as meant |
| A scheduled turn that never fired | — | Not a call: MeepOps reconciles the record before anything is replayed |
| The worker token refused or near its limit | Waits | Operations, that day |

For example:

```
- **Waits** · MeepOps → Operations: The worker token is at 92% of its limit. Holds up: the meeps' afternoon turns.
- **Tells** · MeepOps → Coordination: The Registrar's memory is tight.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "MeepOps" <file.md> --health <onTrack|atRisk|offTrack>
```
