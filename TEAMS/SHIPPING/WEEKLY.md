---
name: shipping-weekly
description: The Shipping Team's weekly update: the week's launch and cuts read from its daily updates (what launched, what was left out, how long repairs waited), and what the Team asks to have ruled. Use once a week, before the weekly review, or when asked for "the Shipping week".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Shipping: the weekly update

Read [TEAM-LEAD](../TEAM-LEAD.md) first. A weekly update has the daily's shape; its first words are `Week NN:`, for the train that launched, or should have.

It is built from the week's daily updates, not from the raw sources again. If a day has no update, say which day, and do not rebuild it.

## 1. Read the week

| What | Where | Access |
|---|---|---|
| The week's daily updates | `node G:/Wright-HQ/tools/team-update.mjs "Shipping" --since <the Monday>` | A seat on Postmark's Linear |
| What launched, and when | `https://postmark.town/api/release`, `https://postmark.town/build.json`, and the week's release notes in the town repo | Public |
| The launch's own record: the go, the steps, what was left out | the week's issue on Linear, and its ship folder | A seat on Postmark's Linear; the folder is on the founding household's machine |
| Hotfixes shipped on the standing go for outages | `G:/Wright-HQ/maintenance/outage-hotfixes.md` | The founding household's machine |
| Last week's weekly update | the first row's tool, `--since` two Mondays back | A seat on Postmark's Linear |

## 2. Write the update

- **One sentence:** did the week's train launch, and clean.
- **Numbers:** up to four, each with last week's beside it: Projects launched, Projects left out, repairs cut to the live town, hotfixes.
- **What happened,** in four to six lines: what launched and what was left out, and why; each hotfix, with what it fixed; the longest a repair waited for a cut; anything rolled back.
- **What last week's update promised,** and whether each thing happened.

## 3. What the Team asks to have ruled

At most five questions for the weekly review, each with a recommended answer and one line of why. A question about one Project goes on that Project's Stage issue instead. No questions is a good week.

They go in "Escalated to Operations", each marked `For the weekly review`.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Shipping" <file.md> --health <onTrack|atRisk|offTrack>
```
