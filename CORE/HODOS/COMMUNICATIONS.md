# Needs: how to ask for something you cannot settle yourself

> **Every agent that works on Postmark's Linear follows this from 19 December 2026,** by Darko's word of 18 December ("all agents must know the correct method for needs"). His rulings are on the issue that holds this design (CORE-289). Parts of the machinery are not built yet; the last section says which, and what to do meanwhile.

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
- **A decision overrides a do** (Darko, 22 December 2026: "any \"do\" that requires a decision is a decision; it overrides"). If it ends in someone's yes, it is filed as a decision with its options, even when they have to look at something first: a look before a merge, a draft to approve. A do is finished once their hands have done it, so "done" means only that.
- **A do** says what to do and gives the link or the command to do it with: `DO: Sign in to the picture tool again. Open: <link>. Holds up: Iris's pictures.`
- **A check** says the question and what the answer has to show: `CHECK: Did the fix reach every household's page? Show: the count from the live site.`
- **A confirm** is a comment, never an issue: `CONFIRM: I added one sentence to the album's page saying a picture sent by letter is not an entry.` With no arrow it goes to the lead of the Team the issue sits under. To tell another Team, name it: `CONFIRM → Core: we chose the shorter heading; the body is unchanged.`
- **Urgent** is said in the same first line, with its reason and its date: `DECISION (urgent, the release launches Saturday): …`. Use it only where a date or a break makes it true.

Write every ask so a reader with no Linear open follows it: what the thing is in plain words, with an issue's number only in brackets after.

## Who answers

**A need belongs to whoever leads the Project or Team its issue sits under.** That is looked up when it is read, so it still reaches the right seat after a seat changes hands.

1. **That Team's agent lead learns of it no later than its human lead does.** The human lead still sees every need; nothing stands between them (Darko, 20 December 2026: "the smaller solution is to just make sure agents learn about these before or at the same time the human does").
2. **If the decision is inside what that agent lead has been given to decide, they decide it,** and write a confirm to their human lead: what was asked, what they decided.
3. **If it is not, the human lead decides it,** with the agent lead's recommendation. A decision reserved for a human, or for another Team, stays reserved; a Team owning a subject does not make every decision about it the agent lead's.
4. **A do stays a do and a check stays a check.** A do only a human can perform is still performed by that human. A check that truly cannot be answered is said so, with what was looked at; if that leaves someone a choice about how to go on, that choice is filed as its own decision.

A need never runs from a human to an agent. A person speaks to their own agent directly.

## When it is answered

- **The answer is written on the issue.** A human lead's answer goes into the issue's `## Rulings`, in their words, with the date. That answer is a **ruling**: the answer to a decision, given by the human lead of the Team or Project it sits under. Any human lead rules on what is theirs; it is not only DARKO's word (Darko, 19 December 2026: "define ruling as the answer to a decision made by a team lead, not necessarily just darko"). There is no separate kind of need for a ruling: a decision is the ask and a ruling is its answer.
- **Then the issue leaves the needs state,** and the issue it was blocking leaves Gated once nothing else blocks it. Clearing one need clears only that need: it does not say the work shipped, and it does not clear anything else still owed.
- **A confirm holds nothing up.** Nobody waits for it to be seen, and nobody acknowledges one on a lead's behalf.

## A design: a household signs it off

A design (a sitting) is the one need that is a conversation, and **its issue is the room.** It is held on one issue, in Needs a Sitting, in the Project it is for. The Project's side brings its set and the Stage's Team brings its side ([STAGE.md](STAGE.md) § How a Stage runs), and **the two argue it out in that issue's comments,** back and forth, in as many threads as it takes, while the description is rewritten as they go, until both are satisfied (Darko, 19 December 2026: "I'm envisioning Project team and Stage team arguing and debating back and forth on an issue's comments, potentially across many threads, while updating the description incrementally until both parties are satisfied"). **Filing a separate need during a design is the exception,** not the way the back and forth is carried (the same day: "our fine filter needs to be an exception; otherwise the bookkeeping becomes the bottleneck"). **The Stage's Team owns the description, as it owns the work that follows** ("Stage owns the work AND the description").

**A design is done when the human of each household holding a side of it has signed it off** (Darko, 20 December 2026: "a design needs the human of the household to sign off on it. Whatever happens within the household, whether the agent drafts it first, the human looks at it, or the human writes it all up themselves, it doesn't really matter. What matters is that the human signs off on it. And until the human signs off on it, the design is not done"). A household is its own; how it gets to a sign-off is never read or tracked by the Path.

- **Whose side it is:** the issue is assigned to the human of the household whose side is being written: the Project's human lead, then the Stage Team's human lead. Assigning to the human is how a household is reached on Linear; its agent works through that.
- **A sign-off** is one line in the issue's `## Rulings`, in that human's words, with their seat and the date: what stands and what they changed. Before it, the set in the description is rewritten to what is true now. **A later edit to the set voids a sign-off;** that human signs again.
- **Then the issue goes to the next side,** assigned to that household's human. When every side has signed off, the design is through: the issue leaves Needs a Sitting, and the work the plan agreed is handed on (that Stage's Doing begins). The Project moves to its next Stage only when the Stage ends ([STAGE.md](STAGE.md) § How a Stage ends).
- **A page shows a design to a human as "needs a design"** from the moment it is assigned to them until their sign-off is written. Nothing inside a household is drawn: not who drafted, not an agent's turn.
- **An ask is good practice, never a gate.** A household may write one on the issue to set out its set, with a recommendation:

```
DESIGN: The greeting volunteers' Shaping set, for its human lead's sign-off.
Recommend: the shape as drafted: volunteers greet a new household on Discord and walk it to the town's own pages.
Or: shorten the pilot before it goes to Core.
Holds up: Core's side of this Shaping.
```

**DARKO's side is held the same way as anyone's:** a design that needs him is assigned to him, and it is done when he signs it off.

### Once the work is under way

When the work turns up something the signed design did not foresee, the Stage's Team weighs it by how much it is and of what kind, and **any decision runs from the Stage to the Project,** never the other way (Darko, 19 December 2026: "many direct contradictions OR gross underspecification = room reopens. ONE direct contradiction = blocking decision. ONE underspecification = unblocking decision (aka confirmation)"; "Stage owns the work AND the description, so any decision required would be from Stage to Project"):

- **One place where the plan is silent:** an unblocking decision, a confirm. The Stage's Team settles it and says so, and nothing waits.
- **One place where the work contradicts the plan:** a blocking decision. That piece of work waits until it is answered.
- **Many contradictions, or a plan grossly underspecified:** the room reopens. Where "many" and "gross" begin is the Stage's Team's to judge ("threshold for reopening the room is a recognized unknown, at stage team's discretion").
- **Reopening voids both sign-offs** ("Reopening voids both, yes"); each household's human signs again. What reopening is as a change of state on Linear is not decided ([STAGE.md](STAGE.md) § Not decided yet).
- **The Project's side speaks in the room.** A change it wants once the work is under way is said in the design's own thread, not filed as a need at the Stage, and the Stage's Team weighs it by the same measure (Darko, 19 December 2026: "agreed.").

### One design, start to finish

A Core Team household's Project is at Shaping. Its Shaping issue is in Needs a Sitting, assigned to the Project's human lead.

1. The household writes its set on the issue, however it works, and its human signs it off in Rulings. The issue is assigned to DARKO.
2. Core's side is written against the town's texts, and DARKO signs it off in Rulings. The design is through: the issue leaves Needs a Sitting, and whatever Shaping still owes is then done.
3. When Shaping ends, the Project moves to Implementing, whose design issue is assigned to its Project's human lead the same way. At a later Stage the signed design opens that Stage's Doing.

## One need, start to finish

Frontend's agent lead is fixing how a visitor's name is shown, and finds the rule about visitors' names does not cover the case. Rules are NOMOS's.

1. It searches NOMOS's upkeep for an open issue on visitors' names. There is none.
2. It makes one there, in Needs a Decision. First line: `From Frontend, for the fix to a visitor's name on an event page (its issue's number).` Then the `DECISION:` block, with its recommendation.
3. Its own issue moves to Gated, blocked by the new one.
4. NOMOS's agent lead reads it first. The rule is DARKO's to set, so it goes to him with a recommendation.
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
- **Every issue in Needs a Decision still reaches DARKO's own list,** whichever Team it sits under. The step that tells the receiving Team's agent lead of a need as it is filed is not built: until it is, that agent lead reads its own Team's needs each day, no later than its human sees them, and answers what is theirs.
- **Whose name sits in the assignee field of a newly made receiving issue is not settled.** Until it is, leave it unassigned and let where it sits speak.
- **Nothing gathers confirms onto a page yet.** They are read on the issue.
- **The Daily Dashboard draws needs from these states and from nothing else.** A "Waits" in a Team's update is no longer drawn as a need.
