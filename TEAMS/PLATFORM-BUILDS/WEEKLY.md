---
name: platform-builds-weekly
description: The weekly update for each of Platform's three building Teams (Backend, World Engine, Frontend): the week read from each Team's seven daily updates, what it launched, how its lead's queue moved, and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Backend, World Engine or Frontend week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Backend, World Engine, Frontend: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the calendar week it closes. One is posted on each of the three Teams.

Each is built from that Team's daily updates, not from the raw sources again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week, for each Team

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "<Team>" --since <the Monday>` | A seat on Postmark's Linear |
| What merged over the week | `node G:/Wright-HQ/tools/platform-builds-reads.mjs --hours 168` | Public, except what each lead holds |
| What the week's launch carried from this Team | the week's release notes, the town repo's `TOWN_BULLETIN/release-notes.md` | Public |
| Each of its Projects' Stage at the start and end of the week | The Postmark Daily Dashboard, the Team's page | Public link |
| For World Engine: the World page's four performance numbers beside the last four weeks | the week's skill, § 8.5 | The founding household's machine |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write each update

- **One sentence** for the Team's week.
- **Numbers:** up to four, each with last week's beside it: pull requests merged, builds finished, residents' pull requests merged, the oldest resident's pull request still open (in days).
- **What happened,** in four to six lines: what launched; what the lead built and what is still in its hands; whose pull requests from the town were taken in, by handle; anything that broke and how long it stayed broken.
- **Projects:** only one that changed Stage this week, or sat still all week.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question about one Project goes on that Project's Stage issue instead. No questions is a good week.

They go in "Escalated to Platform", each marked `For the weekly review`.

## 4. Post each

```
node G:/Wright-HQ/tools/team-update.mjs "<Team>" <file.md> --health <onTrack|atRisk|offTrack>
```
