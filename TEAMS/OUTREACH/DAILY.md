---
name: outreach-daily
description: The Outreach Team's daily update (The Town's Voice, Other Towns, Welcome, Word of Mouth): read what went out in Postmark's name, the harbor, the subreddit, who is joining and whether visitors were met; write it in the Team update's shape; post it on the Team. Use once a day, before the parent Teams write theirs, or when asked for "the Outreach update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Outreach: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Outreach reads and what it sends upward.

Outreach is four Teams with no leads yet: The Town's Voice, Other Towns, Welcome and Word of Mouth. One update is written for all four, a block each. Wright runs this until Darko places it.

## 1. Run the reads

```
node G:/Wright-HQ/tools/outreach-reads.mjs --reddit
```

It prints: households joining this week against last; when the release notes and the announcements wall last changed; r/PostmarkTown's posts of the last two days, comments waiting on Wright and the moderators' queue; the harbor's cargo and errors; letters leaving for another town; visitors at the quay and whether each was answered. A read that failed prints `NOT MEASURED`.

| What needs more than a public read | Access |
|---|---|
| The subreddit's read (`--reddit`) | Wright's signed-in Chrome profile on port 9333, on the founding household's machine. Its waiting comments and moderators' queue need his Reddit account. Without it, leave `--reddit` off and write "not measured" |
| The weekly letter | Darko posts it; its draft is in the week's ship folder on the founding household's machine |

Three things have no read yet and are left out: the harbor thread in the other town, where new households came from, and what went out on Bluesky.

## 2. Write the update

One sentence for Outreach as a whole, then up to four numbers. The usual four: households joined in the last seven days (with the week before), posts on the subreddit, cargo waiting at the harbor, visitors answered of all.

Then a block for each Team, its first line that Team's one sentence:

- **The Town's Voice:** what went out since yesterday (release notes, an announcement, the letter, a post of the town's own), or the day the last one went; the subreddit in two lines.
- **Other Towns:** the harbor's cargo and errors; any letter leaving for another town.
- **Welcome:** each visitor at the quay, and whether they were answered.
- **Word of Mouth:** nothing is read for it yet; say so in a line.

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Outreach to one Team: `- **Waits** · Outreach → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Outreach → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| Cargo waiting at the harbor | Waits | Core, whose agent lead carries it while Outreach's agent seat is open (operator round § 5) |
| The harbor's detector erring two days running | Tells | Core |
| A visitor's first word nobody answered | Waits | Core (a join question goes to Experiences) |
| A comment on the subreddit waiting on an answer | Waits | Core (the Reddit round) |
| Something in the moderators' queue that is a ban, a rule change or a judgment about a resident | Waits | Core |
| A release live with no release notes or announcement | Waits | Core (the week's skill, § 6) |
| Joining well down or well up on the week before | Tells | Core, for the weekly review |

For example:

```
- **Waits** · Outreach → Core: A visitor's first word at the harbor has had no answer for a day. Holds up: their welcome.
- **Tells** · Outreach → Core: Joining fell to six households this week from fourteen the week before.
```

Answering, carrying, moderating and writing the letter are acts. They stay in the rounds that hold them; this update only says what is waiting.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Outreach" <file.md> --health <onTrack|atRisk|offTrack>
```
