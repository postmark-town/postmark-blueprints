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

## 3. What goes in "Needs someone above"

| What the reads show | Whose it is |
|---|---|
| A change to a kind waiting for a look before it merges | The Core lead: law waits for his look |
| A new word in use on a page or in a build that LOGOS has not placed | The Core lead, with Wright's read of whether it fits a kind that exists |
| A build that departs from what a kind says | That Team's agent lead, and the Core lead |

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "LOGOS: The Kinds" <file.md> --health <onTrack|atRisk|offTrack>
```
