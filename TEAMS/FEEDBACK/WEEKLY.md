---
name: feedback-weekly
description: The Feedback Team's weekly update: one train's week of testing read from its daily updates (what the testers found, what was answered and fixed, what launched with it open), and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Feedback week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Feedback: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the train whose testing it closes.

It is built from the week's daily updates, not from the testers' thread again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Feedback" --since <the Monday>` | A seat on Postmark's Linear |
| The thread as it stands at the week's end | `node G:/Wright-HQ/tools/feedback-reads.mjs --hours 168` | Public, except its Linear blocks |
| Whether the train launched, and what was left out | the week's issue on Linear, and `https://postmark.town/api/release` | A seat on Postmark's Linear; the release read is public |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence** for the week's testing.
- **Numbers:** up to four, each with last week's beside it: findings, findings answered, findings fixed before the launch, households that tested.
- **What happened,** in four to six lines: what the testers found most; what was fixed in time; what launched with a finding still open, and where that finding lives now; who tested, by handle, with thanks.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question about one Project goes on that Project's Stage issue instead. No questions is a good week.

They go in "Escalated to Quality", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Feedback" <file.md> --health <onTrack|atRisk|offTrack>
```
