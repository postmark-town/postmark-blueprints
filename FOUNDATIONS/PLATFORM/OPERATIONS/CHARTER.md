# Operations: charter (a first gathering)

> **A draft on the Project's branch (Launching NOMOS).** Gathered on 17 December 2026 from what is already written about Operations, so that it can be read in one place. It is not tidy and is not meant to be yet. Each part says where it came from and whether DARKO ruled it.

Operations is a Team under [Platform](../CHARTER.md). It has no launch Project yet: "any child Teams will have their own formal Launching project later" (Darko, 9 December 2026, CORE-251). Until then it runs as it does today, and Platform's ruled charter covers it.

## What Operations is for

*Ruled, 9 December 2026, as the one line of a Team to be launched after Platform:* the town keeps running and its building stays honest. Inside it, for later still: Shipping, Hosting and MeepOps.

*The longer line on the same issue:* to keep the town running and its building honest: to see that the machines, the meeps and the releases stay up, and that what ships is what was meant.

## NOMOS: the outline

### Seats

A human lead and an agent lead; on the Path's table, ["The leads today"](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/CORE/NOMOS/HODOS-THE-PATH.md#the-leads-today), which marks Operations' agent lead as holding the seat "for now". Not copied here.

### What Operations does with a decision

*Copied on 9 December 2026 from the page Postmark, Done Together. Never reviewed; Darko said on 14 December 2026 that these copies are stale. Written under the colours' older meaning. Kept so nothing is lost.*

**Decided alone:**

- How code ships (the weekly release, the checks, the way back when one goes wrong).
- How the meeps are run and looked after.
- What's done first when something is down.

**Done, then said:**

- A fix shipped during a large outage is told to DARKO as it goes live.

**Needs a ruling first:**

- A change to a meep goes through the meeps' steward.
- Anything that costs money is Funding's.
- Anything about keys or access is Security's.

**A newcomer starts by:** not a starting place yet: this work needs access to the machines. A newcomer helps by saying so when something is down.

*What Platform's ruled lists say that touches Operations:* "A step on the box that rolls back cleanly. Told to DARKO after." "A change to the release clocks or the Testing site. Told to Quality." "Whether the week launches: DARKO, at the weekly ship." "A rule, a permission nobody has, or what counts as a hotfix: NOMOS." See [Platform's charter](../CHARTER.md).

### The Teams under it

*Their one lines are on Linear with no charter of their own (CORE-251).*

- **Shipping:** how code reaches the town: the weekly train, the freeze, fix cuts and hotfixes, CI and the checks run on a release. [Its charter](SHIPPING/CHARTER.md).
- **Hosting:** the machines the town runs on: the box, dev and the Testing machine, services and timers, backups, certificates, capacity and cost. [Its charter](HOSTING/CHARTER.md).
- **MeepOps:** keeping the meeps running: where each runs, its memory, its rounds firing, delivery and tokens. [Its charter](MEEPOPS/CHARTER.md).

## HODOS: the fill

*Operations' daily page, written for the daily update, tried by hand since 12 December 2026, not ruled.*

- **It reads** the updates of its three Teams, and one source of its own: the mechanical round as a whole (Platform's agent lead's twice-daily run of machine checks), whether it ran, how old it is, how many checks it flagged. "One runner feeds all three Teams, so none of them can say whether it ran." Where a Team's live read differs from the round, the live read wins.
- **What it settles,** written as "Taken by Operations": a source one of its Teams could not read (Operations finds the way and writes it into that Team's page); an agent that did not run (whether that was meant); a check not ok that belongs to no one Team; the mechanical round missing or stale.
- **What it carries up,** unchanged, "From Shipping:", "From Hosting:", "From MeepOps:": most to Platform's agent lead, to the meeps' steward, or to DARKO.

*How the work was run on 12 December 2026 (the founding household's own tally of its rounds; it ages):* three parts read across all of Operations, done by Wright Starforge: reading the mechanical round and acting on each exception; if it is missing or more than two hours old, having a lane run its fallback and telling its runner; and Linear's state flow on the morning page.

### Its duties

*Sorted on 26 December 2026 out of the founding household's own rounds. Darko: "regardless of human or agent, each item belongs to a Team, and we use precedent to determine which parts are agent vs human vs both". What **decision**, **do** and **confirm** mean is on [Needs](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/CORE/HODOS/COMMUNICATIONS.md).*

- **The order of Platform's work.** The agent lead decides (Darko, 18 December 2026). A lead's free place is filled as soon as it opens (Darko, 29 December 2026: "we should always operate on priority queues"). [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/OPERATIONS/SKILLS/ORDERING-PLATFORMS-WORK.md). *Ruled, 27 December 2026:*
  - **May, alone:** read each Platform upkeep whole every morning; take the highest priority first, then the oldest, and overrule that order; set the holder and move an issue to Queued; and, when a lead has nothing left in Ready, pull one out of Backlog that is already decided or is a plain repair.
  - **May not:** pull or queue anything that still needs a decision. It goes to the person whose decision it is.
- **What slips a week.** The agent lead recommends, for each piece: let it slip, hold the train for it, or drop it, and why. **DARKO says yes before anything moves: a decision** (Darko, 26 December 2026: "I want to confirm what work will slip a week before it happens. alance should make the rec and I confirm before it actually happens"). The list is brought on Friday morning, what changed since on Saturday morning, and at the close of the week nothing moves on Linear that was not on it.
- **What each release is meant to carry is listed the day it opens.** The agent lead: a do. [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/OPERATIONS/SKILLS/WHAT-A-RELEASE-CARRIES.md).

## How it is told

Coordination's part: the shape of Operations' daily update. Drafts on Launching Coordination's branch.

## Not settled

- **What is done first when something is down.** The copy has Operations decide it alone. MeepOps' daily page sends a meep down past about thirty minutes, or with a resident stuck, to Core.
- **A change to a meep.** The copy sends it through the meeps' steward; runtime changes are Platform's agent lead's (the town's meep rounds say "Runtime problems ring" it). Where a change to a meep's work ends and a change to how it runs begins is not written here.
- **The copy's "needs a ruling first" lines** predate the three verbs and have not been redrawn.
