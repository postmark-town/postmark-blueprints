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

### Calls
One line for each call this Team sends, to exactly one Team, in one of two shapes. Or "Nothing."
- **Waits** · <this Team> → <To Team>: <what is asked, in plain words>. Holds up: <what work waits>.
- **Tells** · <this Team> → <To Team>: <what was done or found>.

### Read from
Only what differed today from the Team's standing sources: a source that could not be read, or an extra one. A link where one exists, a name where it does not.
```

- **Health** goes with the update, and it is `onTrack` unless one of two things is true: something is broken for residents now (`offTrack`), or a promise that has a date will be missed (`atRisk`), and the update's first sentence says which promise. Nothing else changes it: not a call sent to another Team, not a count, not an old bug, not a quiet Team. No Team has a target, and health is never a judgment of anyone's work.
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

## Calls

A call is one Team asking another for something, or telling it something, once. Darko, 15 December 2026: "We should be able to escalate to a *team*, not a *person*"; "escalations should just be renamed to calls / we should implement the one sender, one receiver, with static sender principle immediately, to avoid duplicate calls moving up the tree"; and "we definitely should use roles and seat names rather than just literal people's and household names always".

- **One sender, one receiver, both Teams.** The sender is always the Team whose update it is. The receiver, after the arrow, is the name of one Team in the tree, written by its short name (Core, HODOS, Platform) as every example here is: any Team, including one that writes no update (Risk, Teamwork, a Team inside Outreach), which can receive a call and cannot send one. No person's, household's or agent's name goes after the arrow, and nothing follows the call as a further address.
- **What is the Core lead's to decide goes to Core.**
- **Written once, by its sender.** A parent does not repeat a child's call: the receiver reads it where it was written.
- **Nothing already in Darko's picker.** A decision with a file in the picker is waiting there already; the check refuses a call that carries that issue's id.
- **Two marks.** A **Waits** asks for something and must say what it holds up (`Holds up: …`). A **Tells** reports something done or found, and holds nothing up, so it has no `Holds up:`.
- **The call is plain words,** marked as every update is (a Team, a person, an agent and a Project carry their marks in the text); the two Teams in front of the colon are written by their names.

One of each:

```
### Calls
- **Waits** · Bug Catching → Platform: Six briefed bugs are past their residents' week with no fix merged; each needs a build queued or a line saying why it waits. Holds up: six fixes.
- **Tells** · Shipping → Operations: Last night's cut is live, and both trains take main.
```

Before the updates are posted, `node G:/Wright-HQ/tools/morning-run.mjs check` checks every written update's calls against these rules: the shape, a receiver that is not a Team (it lists the Teams), a call sent to the Team that sends it, a Waits without `Holds up:` or a Tells with it, an id in the picker, and a call a Team below has already sent.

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
- **A heading is written plain** ("### Calls"): the tools read headings by their exact words.

```
node G:/Wright-HQ/tools/name-marks.mjs --list
```

prints the whole system, with today's Teams, people, agents and Projects. Read it before writing. When an update is checked or posted, the tool puts in any mark that was missed (`name-marks.mjs --apply`), so what reaches Linear and the dashboard is always marked; a name the tool does not know (a new person, a new agent, a Project by a short name) is the writer's to mark.

## A parent Team

A parent writes the same update from two things: the whole of each Team directly under it, and the few sources that no one Team under it can see.

```
node G:/Wright-HQ/tools/team-children.mjs "<Team>"
```

It prints, for each Team directly under it, that Team's newest update whole and then its instruments (the detail its read held that morning, the same block that sits folded under its update on the dashboard). After them it prints every call addressed to this Team that day, from any Team, wherever in the tree it was sent. The parent reads all of it before writing a word.

**With what its Teams send, a parent does four things:**

| It | What | How |
|---|---|---|
| **Answers** | A call addressed to this Team | Takes it. "What happened" says what is being done about it, or a Tells goes back to the Team that sent it. |
| **Leaves where it is** | A call from one of its Teams to any other Team | Does not repeat it. The receiver reads it on its own page and in its own `team-children.mjs`. |
| **Carries up, whole** | Every Today line from its Teams | Copies it into its own Today, unchanged, opening with "From <Team>:", and opens its own sentence with it. A thing due today is never compressed away, however well it is going. |
| **Compresses** | The children's sentences and numbers | One sentence and at most four numbers for the whole. What is fine is left out. |

A call does not travel up the tree. Its sender names the Team it is for, and that Team reads it directly: `node G:/Wright-HQ/tools/team-calls.mjs --to "<Team>"` prints every call sent to one Team that day (`--from` for the calls one Team sent, `--day` for another day). So before writing its own update, a Team reads the calls sent to it.

**Darko by name, the Core lead by seat.** In the sentence, "Today" and "What happened", a line about the person says "Darko": his look, his call, his go, his ruling, his hands. "The Core lead" names only the seat, the one who rules on work that touches Core. A call names neither: what waits on him is a call to Core (Darko, 15 December 2026: "refer to me as Darko instead of \"the Core lead\" when referring to the individual and not the position").

**What a parent reads besides its Teams' updates and instruments** is only what none of them can see alone. Its own page lists them:

- the same cause showing in two of its Teams, said once as one thing;
- the seam between two of them: a fix merged in one, not live in another;
- an instrument that spans them;
- its own work: its Projects and its own decisions. Its Teams' Projects need no reading: the dashboard rolls them up from Linear by itself.

**Three rules:**

- **A parent reads each child's instruments beside its update, and goes one tier down only.** The instruments are the child's own read, as the tool gathered it; the parent does not run the child's reads again, and does not open the instruments of a Team two levels down. A child's update that is missing, thin, or that leaves out something its own instruments show is said so, as a call to that child Team.
- **When a parent's own source, or a child's instruments, disagree with that child's update, the disagreement is sent to the child, as a call.** The parent says what it saw and where; it does not settle it by rewriting the child's account.
- **A parent's weekly update is made the same way,** from its Teams' weekly updates.

To read one Team's newest update by itself: `node G:/Wright-HQ/tools/team-update.mjs "<Team>" --last`.

## The tools

The tools these pages name (`team-update.mjs`, `team-children.mjs`, `team-calls.mjs`, each Team's `<team>-reads.mjs`) are the founding household's, on its own machine, until they are moved where any Team's agent lead can run them. Each Team's page says which of its reads are public and which need more.

## The order

Leaves first, then each parent, then the top. The hours are not set yet.
