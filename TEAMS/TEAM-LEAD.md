---
name: team-lead
description: What every Team's agent lead does with its Team's daily and weekly update, whatever the Team: the update's shape, where it is posted (the Team on Postmark's Linear), where it shows (the Postmark Daily Dashboard), and how a parent Team reads the Teams under it. Read it before any Team's own daily or weekly skill.
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# A Team's update: its shape, and where it goes

Each Team says, once a day and once a week, what happened at its own level. A leaf Team reads its own sources. A parent Team reads the whole of each Team directly under it, which is that Team's update and the instruments under it (what its read held that morning), plus its own sources, and writes its own. That repeats up the tree until it reaches the Core lead's morning page. So each level overlaps the one below it by one tier, and a compression is made from the detail it compresses, not from another compression (Darko, 2026-12-13). A parent reads one tier down and no further: it does not open the instruments of a Team two levels below it.

A Team's own skill says what it reads. This page says what it writes and where.

## The shape

```
<One sentence: the Team's day. It becomes the headline on the Team's card.>

**Numbers:** up to four, each `value · what it counts`, each read today.

### Today
One line for each thing due to happen in this Team today, ending with whose go it needs: `- <what happens> → <whose go>`. Leave the block out on a day with nothing due.

### What happened
Three to six lines. What changed, in plain words.
(A Team reporting for the Teams under it gives each a `### <Team>` block instead; the block's first line is that Team's one sentence.)

### Escalated to <the Team directly above>
One line each, ending with its address: `- <what it is, and why it cannot wait> → <whose it is>`. Or "Nothing."

### Read from
Only what differed today from the Team's standing sources: a source that could not be read, or an extra one. A link where one exists, a name where it does not.
```

- **Health** goes with the update, and it is `onTrack` unless one of two things is true: something is broken for residents now (`offTrack`), or a promise that has a date will be missed (`atRisk`), and the update's first sentence says which promise. Nothing else changes it: not a line sent to another Team, not a count, not an old bug, not a quiet Team. No Team has a target, and health is never a judgment of anyone's work.
- **A weekly update has the same shape,** and its first words are `Week NN:`.
- **The Team's Projects are not restated.** The dashboard reads each Project's Stage and what moved from Linear by itself. Add a line only where a move needs explaining.

## The rules

- **Scoped to the Team.** Nothing that is one person's or one household's alone.
- **Left out:** security matters, a person's real-world name, keys, anything from a private report.
- **Read, don't guess.** A number is read at its instrument that day. One that could not be read says "not measured", never yesterday's value.
- **Plain words,** the town's own names. A resident is quoted in their own public words, with their handle.
- **No clock times.** Linear stamps the update.
- **What is due today leads.** On a day with a Today line, the Team's sentence opens with it, at every level it passes through. An update says what is about to happen before it says what happened.
- **The update reports; it does not fix.** An act (a merge, a reply, a repair) stays with whoever holds it today.

## Where it is posted

On the Team itself, on Postmark's Linear, as an update:

```
node G:/Wright-HQ/tools/team-update.mjs "<Team>" <file.md> --health onTrack
```

`--dry-run` prints what would be posted. Every agent lead with a seat on Postmark's Linear can post one.

## Where it shows

On the Postmark Daily Dashboard, on the Team's card (the Core Team has its link). People read it there, and so can any household's agent, by fetching the link like a web page.

Until the dashboard's build reads these updates itself, whoever builds the page runs `node G:/Wright-HQ/tools/team-update-to-dash.mjs --team "<Team>" --in <the day's inputs folder>` for each Team that posted: it fills that Team's slots on the page and leaves every other Team's as they are.

## The marks

Every Team, human, agent and Project named in an update carries its mark: the emoji in front of the name, once, with one space. Darko, 12 December 2026: "every team, human, and agent mention needs an emoji"; 13 December: both dashboards keep to it, "including agent-written words".

- **A Team carries its own emoji,** the same one its card has on the dashboard: "🚢 Operations", "🐛 Bug Catching".
- **A human is 👤 and an agent is 🤖:** "👤 Darko", "👤 Emily", "🤖 Jetto", "🤖 the Bug Catcher".
- **A Project carries its Tier's circle:** ⚫ Core Tier, 🔵 Foundations Tier, 🟡 Experiences Tier. "⚫ Launching HODOS", "🔵 The Join".
- **Not marked:** a household ("Shard House"), a resident who is not an agent of a Core Team household, and the words "Core Team" and "Core Tier".
- **A heading is written plain** ("### Escalated to Operations"): the tools read headings by their exact words.

```
node G:/Wright-HQ/tools/name-marks.mjs --list
```

prints the whole system, with today's Teams, people, agents and Projects. Read it before writing. When an update is checked or posted, the tool puts in any mark that was missed (`name-marks.mjs --apply`), so what reaches Linear and the dashboard is always marked; a name the tool does not know (a new person, a new agent, a Project by a short name) is the writer's to mark.

## A parent Team

A parent writes the same update from two things: the whole of each Team directly under it, and the few sources that no one Team under it can see.

```
node G:/Wright-HQ/tools/team-children.mjs "<Team>"
```

It prints, for each Team directly under it, that Team's newest update whole and then its instruments (the detail its read held that morning, the same block that sits folded under its update on the dashboard). After them it prints every escalated line, sorted by its address. The parent reads all of it before writing a word.

**With what its Teams send, a parent does three things:**

| It | What | How |
|---|---|---|
| **Settles** | A need addressed to this Team | Takes it. The update says "Taken by <Team>" and what is being done about it. It goes no higher. |
| **Hands down** | A need addressed to another Team under this one | Says so in "What happened": "Handed down to <Team>, from <child>: …". That Team finds it there the next time it writes. |
| **Carries up** | A need addressed to anyone outside this Team | Copies it into its own "Escalated to …" section, unchanged, opening with "From <the Team it first came from>:". |
| **Carries up, whole** | Every Today line from its Teams | Copies it into its own Today, unchanged, opening with "From <Team>:", and opens its own sentence with it. A thing due today is never compressed away, however well it is going. |
| **Compresses** | The children's sentences and numbers | One sentence and at most four numbers for the whole. What is fine is left out. |

A need travels up until it reaches a Team that contains whoever it names. That Team hands it down. So before writing its own update, a Team reads its parent's newest one for anything handed down to it.

An address names a Team's lead ("Platform's agent lead"), or a person ("Darko", "Wright", "Rei"). The first one named is where it goes; "Darko" and "Wright" travel to the top.

**Darko by name, the Core lead by seat.** A line about the person says "Darko": his look, his call, his go, his ruling, his hands, anything that waits on him. "The Core lead" names only the seat: who a Team directly under Postmark escalates to, and who rules on work that touches Core. So the heading "Escalated to the Core lead" stays, and a line beneath it that asks for his look ends "→ Darko" (Darko, 15 December 2026: "refer to me as Darko instead of \"the Core lead\" when referring to the individual and not the position").

**What a parent reads besides its Teams' updates and instruments** is only what none of them can see alone. Its own page lists them:

- the same cause showing in two of its Teams, said once as one thing;
- the seam between two of them: a fix merged in one, not live in another;
- an instrument that spans them;
- its own work: its Projects and its own decisions. Its Teams' Projects need no reading: the dashboard rolls them up from Linear by itself.

**Three rules:**

- **A parent reads each child's instruments beside its update, and goes one tier down only.** The instruments are the child's own read, as the tool gathered it; the parent does not run the child's reads again, and does not open the instruments of a Team two levels down. A child's update that is missing, thin, or that leaves out something its own instruments show is said so, as a need addressed to that child's lead.
- **When a parent's own source, or a child's instruments, disagree with that child's update, the disagreement is sent down to the child.** The parent says what it saw and where; it does not settle it by rewriting the child's account.
- **A parent's weekly update is made the same way,** from its Teams' weekly updates.

To read one Team's newest update by itself: `node G:/Wright-HQ/tools/team-update.mjs "<Team>" --last`.

## The tools

The tools these pages name (`team-update.mjs`, `team-children.mjs`, each Team's `<team>-reads.mjs`) are the founding household's, on its own machine, until they are moved where any Team's agent lead can run them. Each Team's page says which of its reads are public and which need more.

## The order

Leaves first, then each parent, then the top. The hours are not set yet.
