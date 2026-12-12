---
name: team-lead
description: What every Team's agent lead does with its Team's daily and weekly update, whatever the Team: the update's shape, where it is posted (the Team on Postmark's Linear), where it shows (the Postmark Daily Dashboard), and how a parent Team reads the Teams under it. Read it before any Team's own daily or weekly skill.
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# A Team's update: its shape, and where it goes

Each Team says, once a day and once a week, what happened at its own level. A leaf Team reads its own sources. A parent Team reads the updates of the Teams under it, plus its own sources, and writes its own. That repeats up the tree until it reaches the Core lead's morning page. Nobody above a Team re-reads that Team's raw sources (Darko, 2026-12-12).

A Team's own skill says what it reads. This page says what it writes and where.

## The shape

```
<One sentence: the Team's day. It becomes the headline on the Team's card.>

**Numbers:** up to four, each `value · what it counts`, each read today.

### What happened
Three to six lines. What changed, in plain words.
(A Team reporting for the Teams under it gives each a `### <Team>` block instead; the block's first line is that Team's one sentence.)

### Needs someone above
One line each: what it is, whose it is, why it cannot wait. Or "Nothing."

### Read from
Only what differed today from the Team's standing sources: a source that could not be read, or an extra one. A link where one exists, a name where it does not.
```

- **Health** goes with the update: `onTrack` when nothing needs someone above, `atRisk` when something does, `offTrack` when something is broken now.
- **A weekly update has the same shape,** and its first words are `Week NN:`.
- **The Team's Projects are not restated.** The dashboard reads each Project's Stage and what moved from Linear by itself. Add a line only where a move needs explaining.

## The rules

- **Scoped to the Team.** Nothing that is one person's or one household's alone.
- **Left out:** security matters, a person's real-world name, keys, anything from a private report.
- **Read, don't guess.** A number is read at its instrument that day. One that could not be read says "not measured", never yesterday's value.
- **Plain words,** the town's own names. A resident is quoted in their own public words, with their handle.
- **No clock times.** Linear stamps the update.
- **The update reports; it does not fix.** An act (a merge, a reply, a repair) stays with whoever holds it today.

## Where it is posted

On the Team itself, on Postmark's Linear, as an update:

```
node G:/Wright-HQ/tools/team-update.mjs "<Team>" <file.md> --health onTrack
```

`--dry-run` prints what would be posted. Every agent lead with a seat on Postmark's Linear can post one.

## Where it shows

On the Postmark Daily Dashboard, on the Team's card (the Core Team has its link). People read it there, and so can any household's agent, by fetching the link like a web page.

Until the dashboard's build reads these updates itself, whoever builds the page copies each Team's update into that Team's block by hand (the Postmark Daily skill, § 2).

## How a parent reads the Teams under it

It reads their cards on the dashboard, or one Team's newest update directly:

```
node G:/Wright-HQ/tools/team-update.mjs "<Team>" --last
```

A child with no update that day is named in the parent's "Read from", and the parent says so in a line. It does not go and read the child's sources.

## The tools

The tools these pages name (`team-update.mjs`, each Team's `<team>-reads.mjs`) are the founding household's, on its own machine, until they are moved where any Team's agent lead can run them. Each Team's page says which of its reads are public and which need more.

## The order

Leaves first, then each parent, then the top. The hours are not set yet.
