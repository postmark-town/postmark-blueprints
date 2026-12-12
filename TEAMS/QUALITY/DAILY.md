---
name: quality-daily
description: Quality's daily update, written from the updates of the Teams under it (Bug Catching, Feedback, Security); posted on the Team. Use once a day, after its three Teams have posted and before Foundations writes its own, or when asked for "the Quality update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Quality: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first, and its section "A parent Team": this page only says what is particular to Quality.

Quality finds what is broken or unsafe, before and after it reaches the town. The Teams under it are Bug Catching, Feedback and Security; its own update goes up to Foundations. Wright runs this until Darko places it.

## 1. Read

```
node G:/Wright-HQ/tools/team-children.mjs "Quality"
```

Quality has no source of its own today. What it adds is what its three Teams cannot see alone:

- **The seam between Feedback and Bug Catching:** a tester's finding that should have become a bug post and has not, or a bug the testers keep meeting.
- **The same cause in two Teams:** work that is ready in both and waiting on the same queue.

## 2. What Quality settles

Needs addressed to Quality's human lead or agent lead: whether a Project has passed Testing, which of two colliding Projects gives way, who may test (the Path, clause 15). Each is written as "Taken by Quality".

## 3. What it carries up

Everything else, unchanged. Most of Bug Catching's and Feedback's needs are addressed to Platform's agent lead (a build to queue, a tester to answer) or to Wright as the checker.

**Security's update is carried as it is: one line, that the queue was read.** Nothing is added to it here.

## 4. Write the update

- One sentence: is the ladder moving, is testing being answered, was the queue read.
- Up to four numbers: bugs on an open rung, bugs briefed with no fix recorded, testers' notes with no reply, Projects at Testing.
- "What happened": one line for each Team, then what shows across them.

## 5. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Quality" <file.md> --health <onTrack|atRisk|offTrack>
```
