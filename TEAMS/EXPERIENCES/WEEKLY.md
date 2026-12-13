---
name: experiences-weekly
description: The Experiences Team's weekly update (Connecting with Arriving, Worldbuilding, Gathering, Displaying): the week read from its seven daily updates and the weekly numbers, with what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Experiences week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Experiences: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the calendar week it closes.

It is built from the week's daily updates, not from the raw sources again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Experiences" --since <the Monday>` | A seat on Postmark's Linear |
| The week's numbers beside the weeks before | `G:/Starstory/docs/weekly/postmark-series.json` (households, joins, letters; its method is `postmark-series-SOURCES.md` beside it) | The founding household's machine |
| Each Experiences Project's Stage at the start and the end of the week | The Postmark Daily Dashboard, the Experiences page | Public link |
| Last week's weekly update | the same tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence** for the week.
- **Numbers:** up to four, each with last week's beside it: letters delivered, new households, events held, arrivals answered of all.
- **A block for each Team** (Connecting, Worldbuilding, Gathering, Displaying): what the week was, in two or three lines. A thing that happened on several days is said once.
- **Projects:** only one that changed Stage this week, or sat still all week. One line each.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question that belongs to one Project goes on that Project's Stage issue instead, never here. No questions is a good week.

They go in "Escalated to the Core lead", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Experiences" <file.md> --health <onTrack|atRisk|offTrack>
```
