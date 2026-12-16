---
name: nomos-daily
description: NOMOS's daily update (with Compliance inside it): what the town said on the constitution's public threads, whether its text changed, where its Projects stand, and what was hotfixed; posted on the Team. Use once a day, before Core writes its own, or when asked for "the NOMOS update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# NOMOS: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

NOMOS is the town's rules: what residents may do and build, and who decides. Compliance (does a piece of work fit the Path) sits inside it. Its human lead is the Core lead and its agent lead is Wright, who writes this.

**Risk is not on this page.** Risk's matters (a provider's warning, anything legal) are told to the Core lead privately, as a line of state on his own page and the rest in the terminal.

## 1. Run the reads

```
node G:/Wright-HQ/tools/core-reads.mjs --only nomos
```

| What it prints | Access |
|---|---|
| Where Launching NOMOS and NOMOS's other Projects stand | A seat on Postmark's Linear |
| New comments on the constitution's public threads, and by whom | Public |
| Changes to the constitution's text | Public |
| Compliance: Wright's list of work that does not yet fit the Path | The founding household's machine |
| Issues recorded as hotfixed since yesterday | A seat on Postmark's Linear |

**Not read by the tool:** letters about NOMOS (the mail round quotes each into its thread, so it shows there), and the weekly digest of what the town said.

## 2. Write the update

One sentence, then up to four numbers: new comments on the threads, days since anyone wrote on them, NOMOS's Projects and their Stage, hotfixes.

"What happened", three to five lines: what was said on the threads, in the speaker's own words where short, with their handle; a change to the text, quoted; each Project that moved; each hotfix, with what it fixed. What counts as a hotfix is NOMOS's to say, so each one is named here.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from NOMOS to one Team: `- **Waits** · NOMOS → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · NOMOS → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| A question on a thread that only the Core lead can answer | Waits | Core |
| A Project waiting on a Sitting | Waits | Core |
| A change to law proposed in a build | Waits | Core, before it merges |
| Work that does not fit the Path | Waits | Core, with a drawing of how it would fit |
| The threads silent for a week or more while the draft is open | Tells | Core, for the weekly review |

For example:

```
- **Waits** · NOMOS → Core: Week six's post on the constitution's discussion, and four replies owed since 6 December, wait for a read. Holds up: week six's post and four replies.
- **Tells** · NOMOS → Core: The constitution's threads have been silent for eight days.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "NOMOS: The Rules" <file.md> --health <onTrack|atRisk|offTrack>
```
