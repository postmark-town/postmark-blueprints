---
name: security-weekly
description: The Security Team's weekly update: on which days the private queue was read, what moved on Security's Projects, and what the Team asks to have ruled, with nothing about what any report holds. Use once a week, before the weekly review, or when asked for "the Security week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Security: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) and [Security's daily page](DAILY.md) first. The daily's rule holds here whole: nothing about whether a private report exists, how many there are, or what one says. A weekly update's first words are `Week NN:`.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Security" --since <the Monday>` | A seat on Postmark's Linear |
| Security's Projects: each one's Stage at the start and end of the week | The Postmark Daily Dashboard, the Security page | Public link |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence:** the queue was read every day, or on which days it was not.
- **What happened,** in at most four lines: the days read; a Project that changed Stage or sat still all week; a fix that is live and that the Core lead has said may be told.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, about the Team's own shape and work (who holds a seat, what a household should be told to do), each with a recommended answer. A question that would reveal a weakness is never asked here: it goes to the Core lead in the terminal.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Security" <file.md> --health <onTrack|atRisk>
```
