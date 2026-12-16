---
name: logos-daily
description: LOGOS's daily update: whether the text of the kinds in force changed, what is drafted on a Project's branch, and where Launching LOGOS stands; posted on the Team. Use once a day, before Core writes its own, or when asked for "the LOGOS update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# LOGOS: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

LOGOS says what each kind of thing in Postmark is, so everyone means the same thing by the same word. Its text lives in the World's repo. Its human lead is the Core lead and its agent lead is Wright, who writes this. Like TELOS, it is quiet on most days, and a quiet day is one sentence.

## 1. Run the reads

```
node G:/Wright-HQ/tools/core-reads.mjs --only logos
```

| What it prints | Access |
|---|---|
| Where Launching LOGOS stands | A seat on Postmark's Linear |
| Changes to LOGOS on the World's main: the text in force | Public |
| Changes to LOGOS on a Project's branch: drafted, not in force | Public |

## 2. Write the update

One sentence, then up to three numbers: changes to the text in force, changes drafted on a Project's branch, the Stage of Launching LOGOS.

"What happened", two to four lines. **A change to the text in force is quoted, old words and new,** because it changes what a word means for everyone. A draft on a branch is told in a line, with whose Project it belongs to.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from LOGOS to one Team: `- **Waits** · LOGOS → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · LOGOS → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A change to a kind waiting for a look before it merges | Waits | Core: law waits for his look |
| A new word in use on a page or in a build that LOGOS has not placed | Waits | Core, with a read of whether it fits a kind that exists |
| A build that departs from what a kind says | Waits | The Team that built it (and Core, as its own call) |

For example:

```
- **Waits** · LOGOS → Core: The sketch of LOGOS's parent structure waits for a read. Holds up: LOGOS's parent structure.
- **Tells** · LOGOS → Core: Every new word used this week fits a kind that exists.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "LOGOS: The Kinds" <file.md> --health <onTrack|atRisk|offTrack>
```
