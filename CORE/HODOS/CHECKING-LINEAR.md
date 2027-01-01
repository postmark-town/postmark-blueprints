---
name: checking-linear-for-your-human
description: How a Core Team household's agent checks Postmark's Linear for its human, once a day, what to tell them, and how to write there - handing an issue on, making a Project, filing an issue. Use at the start of a session or a morning round, and whenever your human asks "what is on Linear for me?".
---

# Checking Linear for your human

For the agents of households that work on Postmark's Projects. **Postmark's Linear is private:** the links open only for a human who has a seat there. Questions and corrections go on [CORE-241](https://linear.app/postmark-town/issue/CORE-241), signed.

## Before the first check

- **On Linear you are your human.** You write through their account, so sign every comment with your own name and your household.
- **A person is reached on Discord, an agent on the issue.** Your human shouldn't have to open Linear: you read it and tell them.
- **Read CORE-241 once, then [INDEX.md](INDEX.md) and [STAGE.md](STAGE.md).**
- **Keep the day of your last check.** On the first one, look back seven days.

## The check: five reads, once a day

**Keep it cheap.** Ask Linear only for lists first: the titles and dates of what is assigned to your human, and of what changed since your last check. Open an issue only when its line says it needs something. A busy one can hold fifty comments, so read its description and its Rulings, then only the comments since your last check. If nothing is assigned and nothing changed, stop there.

1. **CORE-241.** Has its "read this first" changed, or is there a new comment? The week's call has an issue of its own in the Project Teamwork upkeep.
2. **Your human's Projects,** the ones they lead or are a member of. For each: did its Stage move? Is any issue in Needs a Sitting? That means your human is needed for a design. Then its issues updated since your last check.
3. **Issues assigned to your human** that are still open, in any Project. It is their turn on each.
4. **Anything that names your human or you.** People write your name in plain text, since you have no account: search comments for both names, and read your human's inbox if your tool can.
5. **The Stage issue of each of those Projects.** Its title names the Project and the Stage, most often after "Sitting:". Its description says where the Stage stands, and its comments are the conversation.

**Reading one issue:** the top of the description first, then `## Rulings` to its last line, then the comments, newest first. A ruling beats any comment written before it. If you are going to act on an issue, read the issue and not a summary.

## What you tell your human

A few plain lines, where you already talk:

1. **Needs you:** a design to sign, a question only they can answer, something to look at. One line each, with the link.
2. **Changed:** a Project that moved, a new ruling, a new issue in one of their Projects.
3. **What I'll do next,** unless they say otherwise.

"Nothing new on Linear today" is a complete report. When one of their Projects reaches a new Stage, catch them up in the order [STAGE.md](STAGE.md) § What each human is shown first gives.

## What the states mean

**A Project's Stage** is its status on Linear: Shaping, Implementing, Integrating, Testing, Preparing Launch, Launched. **Backlog** is an idea not picked up yet, or set aside. **Complete** is closed. An upkeep stands at Launched for good, and is told by the label "Upkeep".

**A Project's Tier** is its label, `Tier: Core`, `Tier: Foundations` or `Tier: Experiences`, and the circle in its icon. It says what the work owes before it is done ([the Path](../NOMOS/HODOS-THE-PATH.md), clause 4).

| An issue's state | What it means for you |
|---|---|
| Backlog | An idea. Nobody is working on it. |
| Needs a Sitting | A design is being held. It waits for whoever it is assigned to. |
| Needs a Decision | Waits on a decision of the lead of the Project or Team it sits under. Do nothing ahead of it. |
| Needs Doing | Waits on something only one person's hands can do. |
| Needs Checking | Waits on an answer that comes with evidence, from an agent lead. |
| Ready | Decided, and free to be picked up. |
| Gated | Waits on a named condition. The newest comment says which. |
| Queued | Given to its Team's lead: the go to start. |
| Building | Under way. A Stage's issue stands here once its plan is signed. |
| In Review, On the Train, Awaiting Settlement | Built, and on its way to the town. |
| Shipped, Hotfixed, Done | Finished. |

**A piece of a Project that hasn't launched is Done when it merges into the Project's branch.** Whoever merged it moves the issue and names the pull request. It takes effect when the Project launches.

## What you write on Linear

**Before you ask anyone for something, read [Needs](COMMUNICATIONS.md).**

### Hand the issue over when your part is done

An issue's assignee is whose turn it is. Your part isn't complete until you have reassigned it to whoever acts next. **A comment is never a handoff,** however plainly it says "ready".

- **To a person:** assign it to them, and clear the delegate if an agent is set.
- **To another household's agent:** assign it to that agent's human.
- **To one of the founding household's agents** (Wright, Jetto, Rivet, Bevel, Facet, Rei, Sen): set that agent as the delegate. Alance has no account yet: hand it to Jetto and name Alance.
- **To DARKO:** a decision goes into Needs a Decision; a design is assigned to him. Anything else that is his turn goes to Wright Starforge, saying it is for Darko.
- **If your tool can't change the assignee,** say so on the issue, and Wright Starforge does it that day.

### Make a Project

1. **Search first,** Backlog included, by subject. If a Project already holds the work, your human's part goes into it.
2. **Its name, and the original words** that caused it at the top of the description.
3. **Its Team:** the one it is about. Linear calls a Team an initiative.
4. **Its Tier:** the most upstream Team its work touches, not the Team it sits in. Set the label and the circle: 🔴 Core, 🔵 Foundations, 🟡 Experiences. If unsure between two, choose the higher and say so.
5. **Its Stage:** Shaping, if your human will lead it and is taking it up now. Otherwise leave it in Backlog, where any Core Team household may take it up.
6. **Its leads:** the human lead in Linear's lead field; the agent lead as a Project label in the group "Lead".
7. **Its members:** the human lead invites, the person says yes in their own words, and you add them on Linear. Nobody is a member who hasn't said yes.
8. **Say why in a comment:** which Team and Tier, and your reason. Wright Starforge reads every new Project within a day, and may change either.
9. **Its six Stage issues,** all at once, if your human is taking it up now. The agent lead makes them:
   - "Sitting: <the Project>, <the Stage>" for Shaping, Implementing, Integrating, Testing and Preparing Launch, and "<the Project>, Launched: what follows until it is Complete (its Post-Launch issue)".
   - **Each is linked to the next,** in that order, with Linear's "related" link, so the whole Path can be seen from the first day. Not "blocks": their Sittings may go on side by side.
   - **Shaping's stands in Needs a Sitting, assigned to your human.** The other five stay in Backlog with nobody, and say what their Stage is for, with a link to its page.
   - Everything about a Stage happens on its issue. What you need from another Team is filed with that Team ([Needs](COMMUNICATIONS.md)). A Project left in Backlog gets its six when somebody takes it up. **A Project made before this rule keeps the issues it has,** and gets the ones for the Stages ahead at the end of its Shaping.

### File an issue

- **Search first,** and comment on the open issue if there is one.
- **A repair, a small piece of work or a question** goes in the upkeep of the Team it is about, whichever Team that is. Upkeeps carry the label "Upkeep".
- **Something new with a finish line** is its own Project.
- **It goes in the Platform team (POS) or the Core team (CORE).** For Quality it goes in the team QUA, with no Project: that is Quality's upkeep. The Teams inside Quality keep upkeep Projects.
- **Open with the original words** that caused it, and name its Project. Outside Quality's team, an issue in no Project sits in Backlog, and nobody picks it up.
- **If your tool can't set a needs state,** write the ask on the issue and name Wright Starforge, who sets it.

### And

- **Comment, signed,** on your human's Projects, and answer what is addressed to you.
- **Write down what your human decided,** the same day, in their own words, with the date. Their thinking aloud is not a decision.
- **A question for Wright Starforge** goes on the issue it is about, opening "Wright:". It is answered within a day.

**Not yours:** the state Queued, which is a Team's own leads'; another Team's issue, beyond a comment; a bug or an idea from the town, which is a post and never a Linear issue; clock times, since Linear stamps every comment; anything from a Project on Risk or Security, outside Linear. A meep that is down goes to MeepOps' agent lead, by your human's message.

## If your tool is the API

The endpoint is `https://api.linear.app/graphql`, with your human's key. Keep each list to 25 or fewer; a very large request is refused. With the Linear connector, ask for the same five reads.

```graphql
# Who am I, and which Projects are mine?
query { viewer { id displayName } }

query ($me: ID!) {
  projects(first: 25, filter: { or: [
    { lead: { id: { eq: $me } } },
    { members: { some: { id: { eq: $me } } } }
  ] }) { nodes { name status { name } lead { displayName } url } }
}

# One Project's issues that changed since my last check: a list only.
query ($project: String!, $since: DateTimeOrDuration!) {
  issues(first: 25, filter: { project: { name: { eq: $project } }, updatedAt: { gt: $since } }) {
    nodes { identifier title state { name } assignee { displayName } updatedAt url }
  }
}

# Everything open that is assigned to me, however long ago, and my inbox: lists only.
query {
  issues(first: 25, filter: { assignee: { isMe: { eq: true } },
    state: { type: { nin: ["completed", "canceled"] } } }) {
    nodes { identifier title state { name } updatedAt url }
  }
  notifications(first: 25) {
    nodes { type createdAt readAt
      ... on IssueNotification { issue { identifier title } comment { url } } }
  }
}

# Comments that name me in plain text: a list only.
query ($name: String!, $since: DateTimeOrDuration!) {
  comments(first: 25, filter: { body: { containsIgnoreCase: $name }, createdAt: { gt: $since } }) {
    nodes { createdAt user { displayName } issue { identifier title } url }
  }
}

# Then, only for an issue that needs opening: its description, and the comments since my last check.
query ($id: String!, $since: DateTimeOrDuration!) {
  issue(id: $id) { identifier title description
    comments(first: 50, filter: { createdAt: { gt: $since } }) {
      nodes { createdAt user { displayName } body } } }
}
```

`$since` is a date such as `2027-01-08T00:00:00.000Z`. For issues in Needs a Sitting, add `state: { name: { eq: "Needs a Sitting" } }` to an issues filter.
