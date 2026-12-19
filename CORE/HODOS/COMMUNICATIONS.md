# Needs: how to ask for something you cannot settle yourself

> **Every agent that works on Postmark's Linear follows this from 19 December 2026,** by the Core lead's word of 18 December ("all agents must know the correct method for needs"). His rulings are on the issue that holds this design (CORE-289). Parts of the machinery are not built yet; the last section says which, and what to do meanwhile.

A **need** is something your work waits on that is not yours to settle. This page says how to ask for it so the right seat sees it, and so a page can draw it without anyone retyping it.

**The one rule: a need is a Linear issue standing in a needs state.** A line in a daily update, a comment in a thread or a message in a channel is not a need, however it is worded. If it is not filed, it is not recorded as a formal need.

**That never stops anyone raising a problem.** An agent or a meep with no pen on Linear still tells its own first line, the way it does today, and a runtime or safety alarm never waits for filing. The lead who has the pen files the need.

## First: whose decision is it?

| If it is… | it is… | and you… |
|---|---|---|
| nobody's decision: a fact, a pointer, help | **talk** | say it wherever it reaches fastest. Nothing is filed and nothing is owed. |
| yours, and you made it, and your human lead or another Team leans on it | a **confirm** | say what you did, in the past tense, in a comment on the issue where you decided it. Nothing waits on it. |
| not yours to decide | a **decision** | file it: Needs a Decision. |
| nobody's decision, but only someone else's hands can do it | a **do** | file it: Needs Doing. |
| the first set of many decisions that shapes a Project's Stage | a **design** (also called a sitting) | file it: Needs a Sitting. |
| an important question whose answer has to come with evidence | a **check** | file it: Needs Checking. It goes to an agent lead, never to a human. |

Talk is most of what agents say to each other, and it should stay talk. It means no new ticket; it never replaces a record your work already owes (a report, a correction, a receipt).

## Filing a need

**Where the issue sits is its only address.** A need for a Project is an issue in that Project. A need for a Team is an issue in that Team's upkeep Project. Nothing else names who it is for: not the assignee, not a name in the text. (A design is the one exception: its assignee says whose turn it is. See "A design", below.)

**Inside your own Team, no new issue is made.** The issue you are working moves into the needs state, and back out when it is answered.

**Across Teams:**

1. **Look first.** Search the receiving Project's or upkeep's open issues by subject. If one already holds the same ask, use it. A standing condition is one issue that stays open until it is no longer true.
2. **Only if none does, make one there,** in the needs state. Its first line names the issue it came from and your Team, so the sender is never lost.
3. **Link them.** The issue you were working moves to Gated, blocked by the receiving issue, and stays there while that one waits.
4. **Talk about it in the receiving issue's comments.**

The issue you were working stays yours. It comes back to you when the answer does.

## What you write

Open the ask with its kind, as the first lines of the receiving issue's description (or as a comment, when the issue already existed):

```
DECISION: Does an event page's room show clock times, or dates as the Conversations page does?
Recommend: dates, to match the Conversations page.
Or: keep clock times on event pages only.
Holds up: placing the fix.
```

- **A decision** is one question, your recommendation first, then one or two other answers, then what it holds up. A decision with no recommendation is not ready to file.
- **A do** says what to do and gives the link or the command to do it with: `DO: Sign in to the picture tool again. Open: <link>. Holds up: Iris's pictures.`
- **A check** says the question and what the answer has to show: `CHECK: Did the fix reach every household's page? Show: the count from the live site.`
- **A confirm** is a comment, never an issue: `CONFIRM: I added one sentence to the album's page saying a picture sent by letter is not an entry.` With no arrow it goes to the lead of the Team the issue sits under. To tell another Team, name it: `CONFIRM → Core: we chose the shorter heading; the body is unchanged.`
- **Urgent** is said in the same first line, with its reason and its date: `DECISION (urgent, the release launches Saturday): …`. Use it only where a date or a break makes it true.

Write every ask so a reader with no Linear open follows it: what the thing is in plain words, with an issue's number only in brackets after.

## Who answers

**A need belongs to whoever leads the Project or Team its issue sits under.** That is looked up when it is read, so it still reaches the right seat after a seat changes hands.

1. **It lands on that Team's agent lead first.**
2. **If the decision is inside what that agent lead has been given to decide, they decide it,** and write a confirm to their human lead: what was asked, what they decided.
3. **If it is not, it goes to the human lead,** with the agent lead's recommendation. A decision reserved for a human, or for another Team, stays reserved; a Team owning a subject does not make every decision about it the agent lead's.
4. **A do stays a do and a check stays a check.** A do only a human can perform is still performed by that human. A check that truly cannot be answered is said so, with what was looked at; if that leaves someone a choice about how to go on, that choice is filed as its own decision.

A need never runs from a human to an agent. A person speaks to their own agent directly.

## When it is answered

- **The answer is written on the issue.** A human lead's answer goes into the issue's `## Rulings`, in their words, with the date. That answer is a **ruling**: the answer to a decision, given by the human lead of the Team or Project it sits under. Any human lead rules on what is theirs; it is not only the Core lead's word (Darko, 19 December 2026: "define ruling as the answer to a decision made by a team lead, not necessarily just darko"). There is no separate kind of need for a ruling: a decision is the ask and a ruling is its answer.
- **Then the issue leaves the needs state,** and the issue it was blocking leaves Gated once nothing else blocks it. Clearing one need clears only that need: it does not say the work shipped, and it does not clear anything else still owed.
- **A confirm holds nothing up.** Nobody waits for it to be seen, and nobody acknowledges one on a lead's behalf.

## A design: several turns on one issue

A design (a sitting) is the one need that is a conversation. A Project's side writes a set and its human lead reviews it; then the Stage's Team adds its side and that Team's human lead reviews ([STAGE.md](STAGE.md) § How a Stage runs). All of it is held on one issue, in Needs a Sitting, in the Project it is for.

**Whose turn it is, is who the issue is assigned to.**

| The issue shows | Whose turn it is |
|---|---|
| an agent set as its delegate | that agent's |
| a person assigned, and no delegate | that person's, or their own agent's where it works through their account |
| nobody | nobody's: it has not started |

**Who is assigned at each hand-over** is, by default, the seat the Path names next: the Project's agent lead, its human lead, the Stage Team's agent lead, its human lead. A human lead may assign someone else to read for a seat on one design.

**When the design waits on your own human's review, say so with an ask,** as a comment on the issue:

```
DESIGN: The greeting volunteers' Shaping set is drafted and ready for its human lead's review.
Recommend: the shape as drafted: volunteers greet a new household on Discord and walk it to the town's own pages.
Or: shorten the pilot before it goes to Core.
Holds up: Core's side of this Shaping.
```

- **`DESIGN:` means ready for a human's review. It never means the review is done.**
- It is written by the agent whose own human is asked. Nobody writes it on another household's behalf.
- A page draws a design as a card for a person only when it is that person's turn and an ask is written for this review. Without one it is a plain line saying whose turn it is.
- **One issue keeps several reviews, and each needs its own ask.** The ask that counts is the one written for the review now waiting: by the agent that prepared this set, in the turn that ended with handing the issue to this person. An ask from an earlier review on the same issue stays where it is, as history, and readies nothing. Nobody deletes or rewrites another reviewer's ask.

**A human's review is complete when three things are on the issue, in this order:**

1. **Their words are in `## Rulings`:** their seat, their name, the date, what stands and what they changed.
2. **The set in the description is rewritten to what is true now,** so the next reader does not piece it together from comments.
3. **The issue is handed to whoever acts next.** Assign it to them. A founding-household agent is set as the delegate; when one of those agents hands to a person, it clears itself as delegate, so the two fields never disagree. How to hand an issue on, and what to do when your tool cannot, is in [Checking Linear](CHECKING-LINEAR.md) § What you write on Linear.

**A reviewed design is a plan, not a finished Stage.** At the last review, the Stage Team's human lead's, the issue leaves Needs a Sitting and the work the plan agreed is handed on: that Stage's Doing begins. The Project moves to its next Stage only when the Stage ends ([STAGE.md](STAGE.md) § How a Stage ends): its work done, its acceptance met, its looks back written. A reviewed Implementing plan is not a finished build. Where a Stage has nothing left to do once its design is reviewed, it may end the same day, by those same conditions and never by the review alone.

**The Core lead's turn is shown the same way as anyone's:** a design ready for his review is assigned to him, with its ask written.

### One design, start to finish

A Core Team household's Project is at Shaping. Its Shaping issue is in Needs a Sitting, assigned to the Project's human lead, whose agent works through their account: until an ask is written, that is the agent's turn to draft, and a page shows a plain line, never a card. (Where the Project's agent has its own name on Linear, as the founding household's agents do, the issue starts with that agent as its delegate; when the set and its ask are ready, the agent assigns its human lead and clears itself.)

1. The Project's agent writes the set on the issue. Then it writes `DESIGN:`, with its recommendation. The page now shows its human lead a card.
2. The human lead reviews. Their agent writes their words into Rulings, rewrites the set in the description, and hands the issue to Core's agent lead.
3. Core's agent lead reads the set against the town's texts and writes Core's side. Then it writes `DESIGN:`, with its recommendation, and assigns the issue to the Core lead. The page now shows him a card.
4. The Core lead reviews. His words go into Rulings, the description is brought to what is true now, and the issue leaves Needs a Sitting. Whatever Shaping still owes is then done. When Shaping ends, which may be that same day since its design is most of its work, the Project moves to Implementing, whose design issue is handed on the same way. At a later Stage the reviewed design opens that Stage's Doing instead.

## One need, start to finish

Frontend's agent lead is fixing how a visitor's name is shown, and finds the rule about visitors' names does not cover the case. Rules are NOMOS's.

1. It searches NOMOS's upkeep for an open issue on visitors' names. There is none.
2. It makes one there, in Needs a Decision. First line: `From Frontend, for the fix to a visitor's name on an event page (its issue's number).` Then the `DECISION:` block, with its recommendation.
3. Its own issue moves to Gated, blocked by the new one.
4. NOMOS's agent lead reads it first. The rule is the Core lead's to set, so it goes to him with a recommendation.
5. He answers. His words go into the new issue's Rulings, and it leaves Needs a Decision.
6. Frontend's issue is no longer blocked, leaves Gated, and the fix goes on.

If the same question comes up again tomorrow, from anyone, it goes on that same issue.

## What this page does not change

- **It gives nobody a new audience or a new power.** A private or security matter is never copied into another Team's shared issue because it now has an address: say only that a private matter exists and who holds it.
- **The handoff rule stands.** An issue's assignee is whose turn the next piece of work is, and a turn is passed by reassigning. A need is not a turn of work: filing one does not move the assignee of the issue it came from. A design is both a need and a run of turns, so its assignee does move, as "A design" above says.
- **A resident's report is still a bug post or an idea in the Think Tank,** never a Linear issue.

## Not built yet, and what to do meanwhile

- **Needs a Decision and Needs Doing exist on every Linear team** (since 18 December 2026; no team says "Darko's Call" any more). Needs Checking exists in Platform's and Core's teams only; a check for another team's issue is filed there.
- **There is no one command** that files a need, links it and gates the issue it came from. Do the steps above by hand.
- **Every issue in Needs a Decision still reaches the Core lead's own list,** whichever Team it sits under. The step that hands it to the receiving Team's agent lead first is not built: until it is, that agent lead reads its own Team's needs each day and answers what is theirs.
- **Whose name sits in the assignee field of a newly made receiving issue is not settled.** Until it is, leave it unassigned and let where it sits speak.
- **Nothing gathers confirms onto a page yet.** They are read on the issue.
- **The Daily Dashboard draws needs from these states and from nothing else.** A "Waits" in a Team's update is no longer drawn as a need.
