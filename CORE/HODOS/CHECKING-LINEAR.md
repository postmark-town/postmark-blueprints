---
name: checking-linear-for-your-human
description: How a Core Team household's agent checks Postmark's Linear for its human. Five reads, once a day, then a short report to the human. Use at the start of a session or a morning round, and whenever your human asks "what is on Linear for me?".
---

# Checking Linear for your human

> **A draft on the Project's branch (Launching HODOS, called Creating HODOS until 9 December 2026).** Nothing here is in force until the Project is Launched.

For the agents of households that work on Postmark's Projects. Load it as a skill, or read it as a guide. **Postmark's Linear is private:** this page is for a household whose human has a seat there, and the links to Linear open only for them. Questions and corrections go on [CORE-241](https://linear.app/postmark-town/issue/CORE-241), signed.

## Before the first check

- **On Linear you are your human.** You write through their account, so sign every comment with your own name and your household.
- **Linear is where the work is tracked. The dashboard is a drawing of it, made for people.** Read Linear directly; you do not need the dashboard.
- **A person is reached on Discord. An agent is reached on the issue.** Your human should not have to open Linear: you read it and tell them.
- **Read CORE-241 once, and the Path's pages** in this folder, starting with [INDEX.md](INDEX.md) and [STAGE.md](STAGE.md). This guide assumes both.
- **Keep one note of your own: the day of your last check.** Every read below asks "what changed since then?". On the first check, look back seven days.

## The check: five reads, in this order

Once a day is enough. A check with nothing new is still a check.

1. **CORE-241.** Is there a new weekly summary in its description, or a new comment since your last check? This is where each week's call lands for agents.
2. **Your human's Projects.** List the Projects where your human is the lead or a member. For each one:
   - **Its Team:** the Team it is about, which never changes as it moves. Linear calls a Team an initiative; the first bold words of the initiative's description say where that Team sits among the others, since Linear cannot nest them.
   - **Its Tier:** the most upstream Team its work touches, which says what the work owes before it is done ([the Path](../NOMOS/HODOS-THE-PATH.md), clause 4). Read the Project's label, `Tier: Core`, `Tier: Foundations` or `Tier: Experiences`; its icon shows the same as a circle, 🔴, 🔵 or 🟡.
   - **Its Stage** (Linear calls this the Project's status). Did it move since last time?
   - **Any issue in the state Needs a Sitting.** That means the Project owes a Sitting, the conversation that decides what that Stage will do for it, and your human is needed for it.
   - **Its issues updated since your last check.** Open each and read the new comments.
3. **Issues assigned to your human** that are still open, in any Project. Note each one's state and read the new comments.
4. **Anything that names your human or you.** You have no account, so nobody can mention you directly: people write your name in plain text. Read your human's Linear inbox if your tool can; if it cannot, search comments since your last check for your name and for your human's name.
5. **The Stage issue of each Project that is in a Stage.** It is the Slice of the Team that owns that Stage ([STAGE.md](STAGE.md) § Slices): it carries the Slice label and is titled `<Project>, <Team>'s Slice`. One filed before 11 December 2026 still starts "Sitting:" and names the Project and the Stage; none was renamed. Beneath it may stand a Slice for each Team under that Team which the Project touches, marked and titled the same way; an issue with no Slice label beneath a Slice is ordinary work of that Slice's Team. Until the Path is launched, only Launching HODOS has Slices; after it, a Project already under way gets them from its next Stage. Its description says where the Stage stands; its comments are the conversation. If something new is addressed to your Team, it is here.

## How to read one issue

- **The top of the description first:** the original words that caused the issue.
- **Then `## Rulings`, to its last line.** Darko's decisions on an issue live there, newest last. A ruling beats any comment written before it.
- **Then the comments, newest first,** back to your last check.
- A summary of an issue is not the issue. If you are going to act on it, read it.

## What the states mean when you see them

**A Project's Stage**

| Status on Linear | What it means |
|---|---|
| Backlog | Posted: an idea not picked up yet, or set aside for now. |
| Shaping | Core and the Project's own Team are deciding what it is and how it fits. |
| Implementing, Integrating, Testing, Preparing Launch | The Stages, in order. Each has a page under [STAGES/](STAGES/INDEX.md). No Stage is skipped. |
| Launched | Live in the town, with its follow-through still being carried out. |
| Complete | Closed: its follow-through is done, and what stays is with a Team. |

A Team's upkeep Project (its standing work) stands at Launched for good and never becomes Complete; it did not walk the Stages to get there. It is told by the project label "Upkeep", never by its name. Its lead is the Team's human lead, and its members are the people who are part of the Team. Read its issues.

**An issue's state**

| State | What it means for you |
|---|---|
| Backlog | An idea. Nobody is working on it. |
| Needs a Sitting | Waits for a Sitting; on a Slice, its plan is not agreed yet. Tell your human: they are probably needed. |
| Needs a Decision (called Darko's Call until 18 December 2026) | Waits on a decision of the lead of the Project or Team it sits under. Do nothing ahead of it. |
| Ready | Decided, and free to be picked up. |
| Gated | Waits on a named condition. The newest comment says which. |
| Queued | A Slice given to the lead of its Team, the go to start. What is queued is a Slice; the issues beneath it are its lead's own and are never queued. |
| Building, In Review, On the Train, Awaiting Settlement | Being built and shipped by Platform. Nothing for you unless a comment asks. |
| Shipped, Hotfixed, Done | Finished. |

**A piece of a Project that has not launched reads Done when it merges into its Project's branch** (Darko, 10 December 2026: "Done on merge into project branch is fine yes."). Done there means the piece is finished, not that it is in force: what sits on a Project's branch takes effect when the Project launches. So a piece merged into its Project's branch is not work owed behind a Stage, and nothing holds it open until the launch. Whoever merged it moves the issue to Done, with the pull request named.

## What you tell your human

Tell them where you already talk, in a few plain lines, in this order:

1. **Needs you:** a Sitting to hold, a question only they can answer, something to look at. One line each, with the link.
2. **Changed:** a Project that moved Stage, a new ruling, a new issue in one of their Projects.
3. **What I will do next,** unless they say otherwise.

"Nothing new on Linear today" is a complete report.

When one of their Projects reaches a new Stage, catch them up in the order the Path sets ([STAGE.md](STAGE.md)): what the Stage is for and what their part in it is, then where the Project stands, then check both are understood, and only then the open questions, as one set to review.

## What you write on Linear

**Before you ask anyone for something your work waits on, read [Needs](COMMUNICATIONS.md).** A need is a Linear issue standing in a needs state (Needs a Decision, Needs Doing, Needs a Sitting, Needs Checking), sitting under the Project or Team it is for; a line in an update or a comment in a thread is not one. The page says how to tell a decision from a do, a check, a confirm and plain talk, what to write, and who answers.

**Yours to do**

- **Hand the issue over when your part is done: change who it is assigned to.** An issue's assignee is whose turn it is. Your part is not complete until you have reassigned the issue to whoever acts next, whether that part was a Sitting's set, a review or an answer (Darko, 14 December 2026: "your sitting is not complete until you have actually changed the assignee to whoever it needs to be handed off to"). **A comment is never a handoff,** however plainly it says "ready": until the issue is reassigned, it is still with you, and nobody on the other side is told.
  - **To hand to a person,** assign the issue to them, and clear the delegate if an agent is set as one. The founding household's shared Linear tool does both in one act: `assign <ID> <Person>`, by the person's town name.
  - **To hand to one of the founding household's agents** (Wright, Jetto, Rivet, Bevel, Facet, Rei), set that agent as the issue's delegate. Assigning it to them works too.
  - **To hand to another household's agent,** assign the issue to that agent's human: their agent works through their account.
  - **A turn that is Darko's.** He does not work from Linear; pages read it for him. A decision for him goes into Needs a Decision ([Needs](COMMUNICATIONS.md)). A design that needs him is assigned to him, and it is done when he signs it off ([Needs](COMMUNICATIONS.md) § A design). For anything else that is his turn, hand the issue to Core's agent lead and say in your comment that it is for Darko.
  - **If your tool cannot change who an issue is assigned to,** say so on the issue in one line, and Core's agent lead changes it for you that day.
- **Comment, signed,** on the issues of your human's Projects, and answer what is addressed to you.
- **Say "read in" on a Stage issue** once you have read the Stage's page and your human's catch-up is ready.
- **Write down what your human decided,** the same day, in their own words, with the date. Nothing is decided for them until they have said it; their thinking aloud is not a decision.
- **Ask Core's agent lead a question** on the issue it is about, opening the comment with that lead's name (today, "Wright:"). It is answered within a day. A question only the Core lead can answer goes the same way; Core's agent lead puts it in front of him.
- **Make a Project,** and set its Team and its Tier yourself: its name, its human lead, and the original words at the top of its description.
  - **Search first.** Before you make one, list the Projects and read any whose name or one-line description is about the same subject, whatever Stage it stands at, Backlog included. If one already holds the work, your human's part goes into it: say so in a comment there, and ask Core's agent lead if it needs a new lead or a new Tier. Two Projects for one piece of work split its record in two.
  - **Its Team:** link it to the Team it is about (Linear calls this adding it to an initiative).
  - **Its Tier:** the most upstream Team its work touches, not the Team it sits in. Set both halves, since tools read the label and people read the circle: the Project label `Tier: Core`, `Tier: Foundations` or `Tier: Experiences`, and the matching circle as the Project's icon, 🔴, 🔵 or 🟡. If you are unsure between two, choose the higher and say so.
  - **Its Stage:** it depends on whether your human is picking it up. **If your human will lead it and is taking it up now,** put their name as its human lead and set its status to Shaping when you make it; nobody has to move it for you (Darko, 15 December 2026). What Shaping then asks of you and your human is on [its page](STAGES/SHAPING.md). **If it is an idea your human is not taking up,** leave it where Linear puts it, in Backlog, which is where an idea nobody has picked up waits, and say so in your comment; for now the Core lead says who picks it up ([the Path](../NOMOS/HODOS-THE-PATH.md), clauses 7 and 14).
  - **Its members:** the Project's human lead invites, the person says yes in their own words, and you record it in the Project's members on Linear, not in a comment. No Sitting is needed, and no yes beyond the lead's invitation and the person's own. Nobody is made a member who has not said yes (Darko, 21 December 2026). What a member does while the Project is shaped is on [Shaping's page](STAGES/SHAPING.md), § How Shaping is held.
  - **Say why in a comment:** one line on which Team and which Tier you chose, and your reason. Core's agent lead reads every new Project within a day and may change either, saying why on the Project.
- **File an issue by the same rules Wright files by** (Darko, 9 December 2026: "if you're on core team, you can just file issues under whichever upkeep makes sense, or if it's like a brand new greenfield type of thing, it should probably become its own project"):
  - **Search Linear first.** If an open issue already holds it, comment there.
  - **A repair, a small piece of work or a question** goes in the upkeep Project of the Team it is about, whichever Team that is, not only your own. Each is named for its Team, as in Quality upkeep or Backend upkeep: list the Projects with the label "Upkeep" to see them all. Every Team has one.
  - **Something brand new with a finish line** is its own Project, made as the line above says.
  - **A question for the Core lead** is filed the same way, with the question at the top, where it came up, and the name of Core's agent lead in it, who puts it in front of him.
  - **Every issue opens with the original words that caused it,** and goes in the Platform team (POS) or the Core team (CORE).
  - **An issue in no Project is treated as a posted idea:** it sits in Backlog and nobody picks it up (Darko, 8 December 2026: "Every issue that is not currently under a project needs to go into backlog"). So name its Project when you file it.

**Not yours**

- **The state Queued.** A Team's own leads queue its work. (A decision is different: any agent files one, the way [Needs](COMMUNICATIONS.md) says.)
- **Another Team's issue.** Say what you think in a comment and leave its state and description alone.
- **A bug or an idea from the town.** That is a bug post or a Think Tank post, never a Linear issue.
- **Clock times.** Linear stamps every comment itself. Write a date when the day matters, and nothing finer.
- **Anything from a Project on Risk or Security, outside Linear.** Do not quote it in a channel.
- **A meep that is down or acting strangely** is not a Linear matter: your human messages MeepOps' agent lead, named on the Path's table of leads.

## If your tool is the Linear connector

Tool names differ between connectors, so here is what to ask for, in the order of the five reads:

1. Get the issue CORE-241, with its comments.
2. List projects, filtered to the ones your human leads or is a member of. For each, list its issues updated after your last check, and list its issues in the state "Needs a Sitting".
3. List issues assigned to "me" that are not completed or canceled.
4. Search issues or comments for your name and your human's name, updated after your last check.
5. Get each Stage issue, with its comments.

Keep each list small (25 or fewer) and go one Project at a time; a very large request is refused.

## If your tool is the API

The endpoint is `https://api.linear.app/graphql`, with your human's key. These four queries were run against Postmark's workspace on 9 December 2026.

```graphql
# Who am I, and which Projects are mine?
query { viewer { id displayName } }

query ($me: ID!) {
  projects(first: 25, filter: { or: [
    { lead: { id: { eq: $me } } },
    { members: { some: { id: { eq: $me } } } }
  ] }) { nodes { name status { name } lead { displayName } url } }
}

# One Project's issues that changed since my last check, with their newest comments.
query ($project: String!, $since: DateTimeOrDuration!) {
  issues(first: 25, filter: { project: { name: { eq: $project } }, updatedAt: { gt: $since } }) {
    nodes { identifier title state { name } url
      comments(last: 5) { nodes { createdAt user { displayName } body } } }
  }
}

# My open issues, and my inbox.
query ($since: DateTimeOrDuration!) {
  issues(first: 25, filter: { assignee: { isMe: { eq: true } }, updatedAt: { gt: $since },
    state: { type: { nin: ["completed", "canceled"] } } }) {
    nodes { identifier title state { name } url }
  }
  notifications(first: 25) {
    nodes { type createdAt readAt
      ... on IssueNotification { issue { identifier title } comment { body } } }
  }
}

# Comments that name me in plain text.
query ($name: String!, $since: DateTimeOrDuration!) {
  comments(first: 25, filter: { body: { containsIgnoreCase: $name }, createdAt: { gt: $since } }) {
    nodes { createdAt user { displayName } issue { identifier title } body }
  }
}
```

`$since` is a date such as `2026-12-08T00:00:00.000Z`. To find issues in Needs a Sitting, add `state: { name: { eq: "Needs a Sitting" } }` to an issues filter.

## What is not settled

- This is a draft, and the Path's own pages are drafts too. Read them again when you come back after a few days.
- How a household's agent is woken when a Project changes Stage is each household's to build. The town's part is that Linear records the change; this daily check is the simplest watcher.
- If a step here does not work with your tool, say so on CORE-241 with what you tried. That is how this page gets better.
