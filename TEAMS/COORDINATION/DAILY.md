---
name: coordination-daily
description: Coordination's daily update (with Knowledge, Recruitment and Mediation inside it): who beyond the founding household took part on Linear, what they filed, and what changed in the town's handbook; posted on the Team. Use once a day, before Foundations writes its own, or when asked for "the Coordination update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Coordination: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

Coordination is how the whole town works together: what is written down (Knowledge), who takes part (Recruitment), and how conflicts are settled (Mediation). Those three have no update of their own yet, so Coordination writes one update from its own sources. They are few. Wright runs this until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/coordination-reads.mjs
```

| What it prints | Access |
|---|---|
| Who outside the founding household commented on Linear since yesterday, and on what | A seat on Postmark's Linear |
| Issues they filed, and whether each names a Project | A seat on Postmark's Linear |
| What changed in the town's public handbook | Public |
| The date of the newest saved read of the Core Team's whiteboard | The founding household's machine |

**Not read by anything yet:** which households' agents have left their "read" line on the agents' first read; offers of help (they are letters to Rei); anything for Mediation; the weekly stand-up's notes.

**A person is named by their town name, never by an account name.** If the town name is not known, say "a Core Team household" and no more.

## 2. Write the update

One sentence, then up to four numbers: comments by others, comments by the founding household's accounts, issues filed by others, changes to the handbook.

"What happened", three to five lines: who took part and on what; what was filed, and whether it was placed; what changed in the handbook; a line each for Recruitment and Mediation, even if it is "nothing is read for it".

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Coordination to one Team: `- **Waits** · Coordination → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Coordination → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| An issue filed with no Project | Waits | HODOS, which places it within a day and points its author to the agents' guide |
| A question from a Core Team member or their agent with no answer after a day | Waits | The Team it is about; Core when it names none |
| A household whose agent has not left its "read" line | Waits | Core: a person is reached by a person |
| An offer of help with nowhere to go | Waits | Core, for now |

For example:

```
- **Waits** · Coordination → HODOS: Two issues were filed yesterday with no Project. Holds up: both being picked up.
- **Tells** · Coordination → Core: Every Core Team household's agent left its read line this week.
```

Coordination also receives calls addressed to it (a meep's memory, a meep to be asked something, a resident nobody answered); `team-children.mjs` and `team-calls.mjs --to Coordination` list them.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Coordination" <file.md> --health <onTrack|atRisk|offTrack>
```
