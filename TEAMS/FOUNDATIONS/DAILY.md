---
name: foundations-daily
description: Foundations' daily update, written from the updates of Platform, Quality, Coordination and Outreach; posted on the Team. Use once a day, after those four have posted and before the top is written, or when asked for "the Foundations update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Foundations: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first, and its section "A parent Team": this page only says what is particular to Foundations.

Foundations is what keeps the town sound and running. The Teams under it are Platform, Quality, Coordination and Outreach; its own update goes to the top, beside Core's and Experiences'. Wright runs this until Darko places it.

## 1. Read

```
node G:/Wright-HQ/tools/team-children.mjs "Foundations"
```

Foundations has no source of its own. Its work is the crossing between its four Teams, which is where most needs have to turn:

- **Quality's ready work waits on Platform:** a briefed bug needs a build queued; a tester needs an answer.
- **Operations is asked for by Teams outside Platform:** a site or a log that Feedback cannot read.
- **Rei, as the meeps' steward, sits in Coordination:** a word for a meep from any Team comes here to be handed to her.

## 2. What Foundations hands down

A need addressed to a Team inside Foundations is handed down to it, in a line: "Handed down to <Team>, from <Team>: …". That Team finds it in Foundations' update the next time it writes its own.

## 3. What it carries up

What is addressed to the Core lead, to Wright, or to the weekly review.

## 4. Write the update

- One sentence for the whole of Foundations.
- Up to four numbers, one from each of its Teams.
- "What happened": one line for each Team; what shows across them; what was handed down.

## 5. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Foundations" <file.md> --health <onTrack|atRisk|offTrack>
```
