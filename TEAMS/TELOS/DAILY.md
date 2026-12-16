---
name: telos-daily
description: TELOS's daily update: where its launch stands, whether a new Project came onto the Path, and whether the vision's own text changed; posted on the Team. Use once a day, before Core writes its own, or when asked for "the TELOS update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# TELOS: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

TELOS is what Postmark is for: the vision everything else is held to. Its human lead is the Core lead and its agent lead is Wright, who writes this. On most days little moves here, and the update is a few lines. That is right: a day with nothing to say is said in one sentence, never padded.

## 1. Run the reads

```
node G:/Wright-HQ/tools/core-reads.mjs --only telos
```

| What it prints | Access |
|---|---|
| Where Launching TELOS stands, and when it last moved | A seat on Postmark's Linear |
| New Projects on the Path since yesterday, each with the Team it is about | A seat on Postmark's Linear |
| Changes to Why Postmark, the vision's own text | Public |
| How many ideas stand in the Think Tank | Public |

**Not read yet:** which ideas the town has staked most. Stakes are the town's signal of what it wants worked on (the Path, clause 7), so this belongs here once it has a read.

## 2. Write the update

One sentence, then up to four numbers: the Stage of Launching TELOS, new Projects on the Path, ideas in the Think Tank, live Projects on the Path.

"What happened", two to four lines: the launch; each new Project by name, with the Team it is about and one line of how it furthers the vision; a change to the vision's text, quoted.

**What does not go here:** a count of questions with nothing said about them, a list of Linear issues, the week's priorities repeated, or a read of the day that is only a summary of what the writer has been doing.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from TELOS to one Team: `- **Waits** · TELOS → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · TELOS → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| The launch, or any TELOS Project, waiting on a Sitting | Waits | Core |
| A new Project that names no Team, or more than one | Waits | Core, which decides what an idea becomes and where it sits |
| An idea the town has staked heavily that nobody has picked up | Tells | Core, which picks |

For example:

```
- **Waits** · TELOS → Core: A new Project names two Teams as what it is about. Holds up: its Shaping.
- **Tells** · TELOS → Core: The town has staked heavily on the moon mission, and nobody has picked it up.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "TELOS: The Vision" <file.md> --health <onTrack|atRisk|offTrack>
```
