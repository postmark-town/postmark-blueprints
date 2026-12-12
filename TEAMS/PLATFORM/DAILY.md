---
name: platform-daily
description: Platform's daily update, written from the updates of the Teams under it (Backend, World Engine, Frontend, Operations) and from what Platform's agent lead queued since yesterday; posted on the Team. Use once a day, after its four Teams have posted and before Foundations writes its own, or when asked for "the Platform update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Platform: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first, and its section "A parent Team": this page only says what is particular to Platform.

Platform is what makes Postmark runnable. The Teams under it are Backend, World Engine, Frontend and Operations; its own update goes up to Foundations. Platform's agent lead queues and orders the work of the three building Teams. Wright runs this update until Darko places it.

## 1. Read

```
node G:/Wright-HQ/tools/team-children.mjs "Platform"
node G:/Wright-HQ/tools/platform-reads.mjs
```

The second is Platform's one source of its own:

| What | Why it is Platform's | Access |
|---|---|---|
| What was moved to Queued since yesterday, for which lead, and by whom | Queuing is Platform's agent lead's own act; no Team under it can report it | A seat on Postmark's Linear |

Where this read is newer than a Team's update and differs from it (a build queued after the Team wrote), the difference is sent down to that Team. Platform uses its Teams' own numbers.

## 2. What Platform settles

Most of what its Teams need is addressed to Platform's agent lead:

- a lead with free slots and nothing Queued, or holding more than three;
- a resident's pull request waiting more than a day for its lead's word;
- an open pull request with no issue behind it, or quiet for days;
- a pull request aimed at a train and unmerged as the cutoff nears;
- a tester's finding with no answer (handed down from Quality, through Foundations).

Each is written as "Taken by Platform", with what is being done. One still open the next day is said again, with its age.

## 3. What it carries up

What is addressed to the Core lead (a look before merge that is money, law or a Core text; a go on the box), to Wright, or to Rei as the meeps' steward.

## 4. Write the update

- One sentence: is the Platform live and healthy, and is its work moving.
- Up to four numbers: the leads' free slots of nine, builds queued since yesterday, residents' pull requests waiting on a lead, open pull requests needing an answer.
- "What happened": what is live, in a line; what was queued; what Platform has taken; what shows across its Teams.

## 5. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Platform" <file.md> --health <onTrack|atRisk|offTrack>
```
