---
name: meepops-weekly
description: The MeepOps Team's weekly update: the week's agent uptime, memory and cost read from its daily updates and the seven-day token table, and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the MeepOps week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# MeepOps: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the calendar week it closes.

It is built from the week's daily updates. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "MeepOps" --since <the Monday>` | A seat on Postmark's Linear |
| Tokens per agent, day by day, for seven days, and the Codex weekly quota | `node G:/Wright-HQ/tools/meeps-days.mjs --fragment <file> --json <file>` (about two minutes) | The founding household's machines |
| MeepOps' Projects: each one's Stage at the start and end of the week | The Postmark Daily Dashboard, the MeepOps page | Public link |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence** for the agents' week.
- **Numbers:** up to four, each with last week's beside it: days every town meep ran, meeps held at any point, the town meeps' calls, the Codex quota left at the week's end.
- **What happened,** in three to five lines: any agent down or held, how long, and what fixed it; whose memory was tight and what was done; the day the cost moved most, and why.
- **Projects:** only one that changed Stage this week, or sat still all week.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. No questions is a good week.

They go in "Escalated to Operations", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "MeepOps" <file.md> --health <onTrack|atRisk|offTrack>
```
