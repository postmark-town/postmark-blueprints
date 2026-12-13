---
name: hosting-weekly
description: The Hosting Team's weekly update: the week's uptime, alarms and changes on the box read from its daily updates, and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Hosting week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Hosting: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the calendar week it closes.

It is built from the week's daily updates, not from the box again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Hosting" --since <the Monday>` | A seat on Postmark's Linear |
| What changed on the box at the week's launch | the week's issue on Linear | A seat on Postmark's Linear |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence:** was the town up all week.
- **Numbers:** up to four, each with last week's beside it: days with every probe green, restarts, alarms raised, alarms still open at the week's end.
- **What happened,** in three to five lines: any time the town was down or slow, how long, and what fixed it; alarms that came and went; what changed on the box.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question that would name an open weakness is never asked here: it goes to the Core lead in the terminal.

They go in "Escalated to Operations", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Hosting" <file.md> --health <onTrack|atRisk|offTrack>
```
