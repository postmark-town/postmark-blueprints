---
name: bug-catching-weekly
description: The Bug Catching Team's weekly update: the week on the bug ladder read from its seven daily updates, what the week's launch shipped, and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Bug Catching week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Bug Catching: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the calendar week it closes.

It is built from the week's daily updates, not from the raw sources again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Bug Catching" --since <the Monday>` | A seat on Postmark's Linear |
| The ladder as it stands at the week's end | `node G:/Wright-HQ/tools/bug-catching-reads.mjs` | Public, except its last two blocks |
| What the week's launch carried | the week's release notes, the town repo's `TOWN_BULLETIN/release-notes.md` | Public |
| Stamps paid on the ladder this week | the credit audit over seven days: `node G:/Wright-HQ/tools/mint-audit.mjs --since <the Monday>` | The founding household's machine |
| Last week's weekly update | the same tool as the first row, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence** for the week.
- **Numbers:** up to four, each with last week's beside it: bugs reported, bugs shipped, bugs on an open rung at the week's end, bugs past a week on their rung.
- **What happened,** in four to six lines: what came in and from whom; what shipped, and by which road (a launch, a repair, a settlement); where the ladder was stuck all week; any dispute or re-credit.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question about one bug goes on that bug's issue instead, never here. No questions is a good week.

They go in "Escalated to Quality", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Bug Catching" <file.md> --health <onTrack|atRisk|offTrack>
```
