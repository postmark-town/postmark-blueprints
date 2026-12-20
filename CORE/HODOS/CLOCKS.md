---
name: the-clocks
description: The two clocks that move work into the live town (the weekly train for Projects, and the world settlement for what households make) and the three roads a change can take (a train, a repair, a hotfix). What is ruled today, and what the Project that settles it still has to decide. Use when asking when a Project, a repair or a household's change reaches the town.
---

> **A draft on the Project's branch (Launching HODOS, called Creating HODOS until 9 December 2026).** Nothing here is in force until the Project is Launched. The train is part of Launching HODOS since 9 December 2026, and its shape is settled in that Project's Shaping (Linear POS-1368): this page holds what is ruled there, and who decides on a train is in the Path, clause 15. What counts as a hotfix is NOMOS's to say (Linear CORE-255). Lines marked **[OPEN]** are not decided.

# The clocks

## Two clocks

- **The weekly train** moves Projects through the Foundations Stages. A train is a weekly bundle of Projects that launch together; it is named for the week it launches in. What flows through it is a Project, not a change (Darko, 5 December 2026: "What flows through a cycle is a project").
- **The world settlement,** twice a day, moves what households make. It is the default cadence for Experiences Tier changes (Darko, 5 December 2026: "to make things elegant, let's say the world settlement is the default cadence for Experiences or gold-tier changes to take place in Postmark"). A Project rides a train, whatever its Tier (below).

## One train's life

The names are ruled: the Testing site, the Integrating cutoff, the Testing cutoff and Testing Last Call (5 December 2026). The days below are those of the train that launches on 20 December 2026, as drawn on the page Postmark, Done Together.

1. **The train opens** (a Saturday). Projects join it as each finishes Integrating.
2. **The Integrating cutoff:** the next Saturday, 06:00 UTC. It closes to new Projects; a later one rides the next train.
3. **Testing opens** on the Testing site the next day, once the train before it has launched and freed the site.
4. **Testing Last Call** (the Friday): a finding after it may not be fixed in time. It "gives the Quality lead time to escalate any incomplete project test checklists for projects that need to be launched that week" (Darko, 5 December 2026).
5. **The Testing cutoff:** Saturday, 06:00 UTC. A Project with anything open on its checklist is left out, and rides the next week's train as no new Project (ruled 5 December 2026).
6. **The launch,** on the Sunday between 00:00 and 06:00 UTC, before that day's first settlement (ruled 5 December 2026).

So anything new reaches the live town no sooner than about eight days after it is ready (Darko, 5 December 2026: "get merged to the train before Saturday 6 UTC, and potentially ship after just 8 days").

**Who decides on a train** is written in the Path, clause 15: a Project's human lead says it is ready to join; Quality's human lead says it passed Testing; and a train launches on the Core lead's go, and by rule with a stop once three trains have launched clean.

**Who runs a train, by hand:** Operations' agent lead opens each week's train, carries each Project that has joined, and asks the Core lead for the go before the launch merge, which is a person's own. It is recorded on the week's own issue. A miss shows as a Saturday with no train (assigned at Launching HODOS's Integrating, 11 December 2026).

**Which Projects ride the train** (Darko, 10 December 2026): every Project while it is in the Foundations Stages, from Implementing to Launched, whatever its Tier. So a Core Tier Project's texts go live in step with the code they describe.

**The trains' names** (Darko, 10 December 2026): the train still taking Projects is the **Integrating train**; the one on the Testing site is the **Testing train**; the moment a train reaches the town is its **launch**; and a train that has launched is a **release**. Branch and tag names stay as they are.

**When a Project is left out at the Testing cutoff,** it is taken out of the train with one reviewed revert, and the train gets a one-day re-test that Saturday: the testers walk only the checklist items the removed Project touched, plus sign-in and mail (Darko, 11 December 2026: "A one-day re-test, on the Saturday"). The train launches on that day's yes, which is a NOMOS and Risk call, held by the Core lead for now: a Project pulled off at the last minute is an edge case, not only a question of quality (Darko, 20 December 2026: "this is something that's very much a nomos and risk problem, not just a quality problem … I think this needs to be written down as a nomos and risk problem that currently I own"). The re-test has a named person on duty each week. Naming that duty is part of Launching Quality; until then it is the Core lead's, to do or to hand to someone ("we should have a designated person on duty for this week to week as part of Launching Quality; till then it can just be my responsibility to either do or delegate as needed").

## Three roads to the live town

| Road | What it carries | How soon |
|---|---|---|
| **A train** | A Project: anything new for the town to judge | About eight days at the soonest |
| **A repair** | A change that makes the town do what was already decided; a bug fix is one kind | On the next twice-daily cut to the live town |
| **A hotfix** | What cannot wait for either | At once, on the Core lead's go |

- Whether a change goes by train or as a hotfix is asked, never assumed.
- **A small new thing has no road of its own.** If it is urgent enough it is a hotfix. If it is not, it folds into a Project already under way, where it may be added to that Project's Testing checklist as a fix, or it waits as an idea or a Backlog issue until it is bundled into a Project (Darko, 5 December 2026: "small new things that are sufficiently urgent would just fall into hotfix, while small things that are not urgent would go through the Cycle, either folding into a current Project … or it can wait as a Think Tank Idea / linear backlog issue, to be bundled into a project eventually").
- A Team's repairs, and its hotfix issues that belong to no Project, are filed in that Team's upkeep project. Each Team has its own, made when its first such issue appears (Darko, 6 December 2026: "I think we actually need upkeep projects to organize hotfix issues").

## Where the work sits while it waits

- **A Project's own branch,** `project/<slug>`, in every repository it touches, holds its changes through Implementing and Integrating. A fix found in Testing lands on that branch first.
- **The Testing site** runs the train under test. Branch and host names may keep their old `uat` names.
