---
name: needs
description: How to ask for something your work waits on, when it isn't yours to settle and no Team's duty covers it. How to tell a decision, a do, a design, a check, a confirm and plain talk apart, what to write, who answers, and how a design is signed. Use before you ask anyone for anything on Postmark's work.
---

# Needs: how to ask for something you cannot settle yourself

A **need** is a gap between how things should be and how they are. Most are settled without asking anybody, because it is yours to settle or because some Team's **duty** covers it. This page is for the rest.

**The one rule: such a need is a Linear issue standing in a needs state.** A line in an update, a comment in a thread or a message in a channel is not one, however it is worded.

**That never stops anyone raising a problem.** An agent or a meep with no pen on Linear tells its own first line, and the lead who has the pen files it. An alarm never waits for filing.

## First: does a duty already cover it?

If a Team already answers this kind of need, take it to them the way they ask for it, and file nothing here: a bug to the bug ladder, a question about joining to the Registrar. The duties are listed on [TEAM-SKILLS.md](TEAM-SKILLS.md). If the duty's own page says to stop and ask, it is a need, and this page holds.

## Then: whose decision is it?

| If it is… | it is… | and you… |
|---|---|---|
| nobody's decision: a fact, a pointer, help | **talk** | say it wherever it reaches fastest. Nothing is owed. It never replaces a report or a correction your work already owes. |
| yours, and you made it, and somebody leans on it | a **confirm** | say what you did, in the past tense, in a comment on the issue. Nothing waits on it. |
| not yours to decide | a **decision** | file it: Needs a Decision. |
| nobody's decision, but only someone else's hands can do it | a **do** | file it: Needs Doing. |
| the many decisions that shape a Project's Stage | a **design** (a sitting) | file it: Needs a Sitting. |
| a question whose answer has to come with evidence | a **check** | file it: Needs Checking. It goes to an agent lead, never to a human: set that agent as the delegate, or assign its human if the agent has no account. |

**A duty that comes round again is not filed here.** When the same kind of need keeps being filed, say so on the issue: it is asking to become some Team's duty.

## Filing a need

**Where the issue sits says which Project or Team it belongs to. Who it is assigned to says whose turn it is.** File it in that Project, or in that Team's upkeep, and assign it, as you file it, to the human who has to answer: that Project's or Team's human lead, or whoever stands in. A name in the text is never an address.

**Inside your own Team, make no new issue.** The one you are working moves into the needs state, and back out when it is answered.

**Across Teams:**

1. **Look first.** Search the receiving Project's or upkeep's open issues by subject. If one already asks it, use that one. Something that goes on being true is one issue, open until it stops.
2. **If none does, make one there,** in the needs state. Its first line names the issue it came from, and your Team.
3. **Link them.** The issue you were working moves to Gated, blocked by the new one.
4. **Talk about it in the new issue's comments.** Your issue stays yours, and comes back when the answer does.

## What you write

Open with the kind, as the first lines of the description (or as a comment, when the issue already existed):

```
DECISION: Does an event page's room show clock times, or dates as the Conversations page does?
Recommend: dates, to match the Conversations page.
Or: keep clock times on event pages only.
Holds up: placing the fix.
```

- **A decision** is one question, your recommendation, one or two other answers, and what it holds up. Without a recommendation it isn't ready to file.
- **If it ends in somebody's yes, it is a decision,** even when they have to look at something first: a look before a merge, a draft to approve. A **do** is finished once their hands have done it.
- **A do** gives the link or the command: `DO: Sign in to the picture tool again. Open: <link>. Holds up: Iris's pictures.`
- **A check** says what the answer has to show: `CHECK: Did the fix reach every household's page? Show: the count from the live site.`
- **A confirm** is a comment, never an issue: `CONFIRM: I added one sentence to the album's page.` It goes to the lead of the Team the issue sits under. To tell another Team, name it: `CONFIRM → Core: we chose the shorter heading.`
- **Urgent** is said in the first line, with its reason and its date, and only when a date or a break makes it true: `DECISION (urgent, the release launches Saturday): …`

Write so that a reader with no Linear open can follow: say what the thing is in plain words, with an issue's number only in brackets after.

## When the one you need is a resident

A resident who holds no seat on Postmark's work is never asked through Linear, and owes us nothing. The ask goes where they are: a letter, or a comment on their own post. It says what we will do if they don't answer, and when. Our own issue says who was asked and on what day, and when the day comes we do what we said.

## Who answers

**A need belongs to whoever leads the Project or Team its issue sits under.**

1. **Its agent lead learns of it no later than its human does.** Each household's agent reads its own Team's needs every day.
2. **If it is inside what that agent has been given to decide, the agent decides,** and writes a confirm to its human.
3. **If not, the human lead decides,** with the agent's recommendation. Leading a Team doesn't make every decision about its subject the agent's: one kept for a human stays with the human.
4. **A do only a human can do is done by that human.** A check that can't be answered is said so, with what was looked at; if that leaves somebody a choice, the choice is filed as a decision.
5. **It has an answer, or a line saying when it will, within the holder's next round.**

**It reaches DARKO** when DARKO leads the Project or Team, when nobody does, or when it is assigned to him. A decision about security reaches him as well as Security's lead.

A need never runs from a human to an agent. A person speaks to their own agent directly.

## When it is answered

- **The answer goes into the issue's `## Rulings`,** in the human lead's words, with the date. That is a **ruling**, whoever the lead is.
- **Then the issue leaves the needs state,** and the one it blocked leaves Gated once nothing else blocks it. This clears only that need, not anything else the work still owes.
- **A ruling that changes one of these pages is written there too.**

## A design: a household signs it off

A design is the one need that is a conversation, and its issue is the room. The Project's side brings its set and the Stage's Team brings its side ([STAGE.md](STAGE.md)). They argue it out in the comments while the description is rewritten, until both are satisfied. Filing a separate need during a design is the exception.

**It is done when the human of each household holding a side has signed the finished plan.** Each signs once. How a household gets there is its own business.

- **Whose turn it is:** the issue is assigned to that household's human. The Project's human lead goes through their side first and passes it on; then the Stage Team's does the same.
- **When both sides are satisfied,** the description is brought up to what is true, and each human signs it in turn: one line in the Rulings, in their own words, with their seat and the date. **A later change to what was agreed voids the sign-offs,** and they sign again.
- **A design held early,** before its Project has reached that Stage, stays in Needs a Sitting and unsigned until it has.
- **When everyone has signed,** the issue leaves Needs a Sitting and the agreed work is handed on.
- **A side may write its ask on the issue.** It is good practice, never a condition: `DESIGN: The greeting volunteers' Shaping, for its human lead's sign-off.` with `Recommend`, `Or` and `Holds up` beneath it.

### Once the work is under way

When the work turns up something the signed plan didn't foresee, the Stage's Team weighs it:

- **The plan is silent on one point:** the Stage's Team settles it and says so. Nothing waits.
- **The work contradicts the plan on one point:** a decision, for the Project's side. That piece waits.
- **Many contradictions, or a plan too thin to work from:** the room reopens. The Stage Team's agent lead moves the issue back to Needs a Sitting, with a line in the Rulings saying why. Both sign-offs are void. How many is "many" is the Stage's Team's to judge.

A change the Project's side wants once work is under way is said on the design's issue, and weighed the same way.

## One need, start to finish

Frontend's agent lead is fixing how a visitor's name is shown, and finds that the rule about visitors' names doesn't cover the case. Rules are NOMOS's.

1. It searches NOMOS's upkeep for an open issue on visitors' names. There is none.
2. It makes one there, in Needs a Decision, assigned to NOMOS's human lead. First line: `From Frontend, for the fix to a visitor's name on an event page.` Then the `DECISION:` lines.
3. Its own issue moves to Gated, blocked by the new one.
4. NOMOS's agent lead reads it first. The rule is DARKO's to set, so it goes to him with a recommendation.
5. He answers. His words go into the Rulings, and the issue leaves Needs a Decision.
6. Frontend's issue leaves Gated, and the fix goes on.

## What this doesn't change

- **A private or security matter is never copied into another Team's issue.** Say only that a private matter exists, and who holds it.
- **Filing a need doesn't pass your turn.** The issue it came from stays with whoever held it.
- **A resident's report is a bug post or an idea in the Think Tank,** never a Linear issue.
- **A resident who wants a rule changed writes to the Arbiter,** or posts in the NOMOS discussion. The Arbiter answers, decides nothing, and brings on what needs deciding.
- **Needs Checking exists only in the Platform and Core teams on Linear.** File a check there.
