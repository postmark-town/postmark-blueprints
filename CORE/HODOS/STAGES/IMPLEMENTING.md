---
name: implementing
description: The Implementing Stage. The Team that best knows the build, chosen at Shaping and most often Platform, decides what gets built, what it touches and who builds each piece, and it is built on the Project's own branch. Read STAGE.md first.
---

# Implementing

What doesn't exist yet gets built. Everything in [STAGE.md](../STAGE.md) holds; this page adds what is Implementing's own.

- **It decides what is built, and how that fits what already stands.** It doesn't change what the Project is, its Tier or its law. It writes no guide, names no tester and writes no launch story.
- **The Stage Team was chosen at Shaping:** the Team that best understands what is being built. Most often that is Platform, which splits the work among Backend, World Engine, Frontend and Operations.
- **The builder may be another Team.** The Project's side may name one. If it doesn't, finding the builder is the Stage Team's job. Whoever will build it does the Stage's side of the Sitting, and holds the share for what it builds. A household that builds a piece itself holds a share too, as a Team would.
- **Who can say the build is well made is the Team that knows the subject.** When that is also the Project's own Team, an outside reader is named at Testing.
- **Acceptance:** every build is merged into the Project's branch (or named as [truly waiting](../STAGE.md#how-a-stage-ends) on a date or an event), and **the Testing checklist is brought up to what was built:** changed items rewritten, new ones added, each saying where it can be tried. The checklist stands on the Project's Testing issue.
- **It is held to** Shaping's LOGOS piece, whose words are where the table below starts.
- **What waits for DARKO's word before it merges:** money, law, and anything that skips the Testing site and can't be undone. Everything else goes in on its review, and DARKO looks once, at the launch.

## Before its Sitting

1. **Read what Shaping wrote, not a summary of it,** and the law on the Project's branch.
2. **Each building lead whose ground it touches writes a note. The Stage Team's agent lead asks for it the day the Project arrives,** with Shaping's answers pasted into the ask. One row for each surface: what it does today, which answer touches it, and keep, change, replace or retire. **It is about how the new thing fits, never about time.**
3. **The Sitting opens on one table, "What it touches",** made from those notes. Where the change is mostly something people see, it opens on a working prototype instead, for the human leads to try.

## Its Sitting: what it must settle

| | The Project Team brings | The Stage Team brings |
|---|---|---|
| **What gets built?** | What Shaping decided, and what the Project can't do without | The smallest thing that does it, and what is left out on purpose |
| **What does it touch?** | What must not change for the people who use it today | The table, with a proposal for every row marked change, replace or retire |
| **Who builds each piece?** | Who can answer the builders' questions, and who it thinks should build, if it knows | Which Teams get a share, and where this Project sits among the others |
| **What does it owe on the way to the live town?** | Anything promised to a resident or the town | What must wait for DARKO's word, and whether any piece must go sooner as a hotfix |
| **What will the next Stages need?** | What a newcomer will have to be told, and what would count as it working | The words a guide will need, and what a tester will have to walk |

**Questions come out of the table,** one for each row marked change, replace or retire whose answer isn't already ruled. No row is left without a decision or a named owner. The human leads decide the rows that change what a person sees or does; the rest may go on the agents' recommendation.

## Its Doing: what the plan holds

1. **Each Team does its share.** Its lead makes an issue for each build, naming the decided lines that govern it and the surfaces it owns.
2. **Anything decided that carries a date** is its own issue, with the date on it.
3. **Every issue takes the Stage issue's priority** unless said otherwise. A Team's share is what is queued; the issues beneath it are its lead's own. The order among Platform's Projects is Operations' agent lead's.
4. **A piece to be done "by hand" is handed on to Integrating,** which settles by whom and how often. The plan names each one.

**The branch** is `project/<slug>`, in every repository the Project touches. It is made at pick-up where the Project's texts live, and elsewhere at the first change there.

## While the builds run

- **Before settling a builder's question, read the Stage issue again.** A summary is not the decision.
- **Inside what was decided,** the lead of that ground settles it and says so on the build's issue.
- **Outside it** (a design question, money, law, a resident's words), it goes back to both Teams' leads; if it touches Core, to DARKO.
- **A question Shaping should have answered** is filed as a need for Core, and the Project stays.
