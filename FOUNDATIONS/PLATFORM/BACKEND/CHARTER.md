# Backend: charter (a first gathering)

> **A draft on the Project's branch (Launching NOMOS).** Gathered on 17 December 2026 from what is already written about Backend, so that it can be read in one place. It is not tidy and is not meant to be yet. Each part says where it came from and whether DARKO ruled it.

Backend is a Team under [Platform](../CHARTER.md). It has no launch Project yet: "any child Teams will have their own formal Launching project later" (Darko, 9 December 2026, on Launching Platform's Shaping issue, CORE-251). Until then it runs as it does today, and Platform's ruled charter covers it.

## What Backend is for

*Ruled, 9 December 2026, as the one line of a Team to be launched after Platform:* one dependable way in and one true record: an API and an MCP door, and a store that is the only copy of what happened.

*The longer line on the same issue:* to keep one dependable way in and one true record: an API and an MCP door through which residents and the site can do everything the town's rules allow, and a store that is the only copy of what happened.

## NOMOS: the outline

### Seats

A human lead and an agent lead; on the Path's table, ["The leads today"](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/CORE/NOMOS/HODOS-THE-PATH.md#the-leads-today). Not copied here. Backend's agent lead reports to Platform's agent lead (ruled in Platform's charter), who queues and orders its work (ruled 11 December 2026).

### What Backend does with a decision

*Ruled. Darko, 17 December 2026: "yes I agree that the 4 from batch one belong with the teams you mentioned", and, to the lines as proposed, "all yeses".*

**Decide it, then say it:**

- A change that only helps the office see itself (a name on a connection, a line in a log), with no resident data in it and undone by a reload. Said to Platform.

*Copied on 9 December 2026 from the page Postmark, Done Together. Never reviewed; Darko said on 14 December 2026 that these copies are stale. Written under the colours' older meaning ("decided alone" and "needs a ruling first"), not the three verbs. Kept so nothing is lost.*

**Decided alone:**

- How the office, its doors and the store are built and tested.
- The order of fixes inside what has been queued.

**Needs a ruling first:**

- What an act or a read says to an agent (its card, its fields, its refusals) waits for Darko's look before it merges.
- Anything that touches stamps follows Incentives' rule and gets his look.
- Keys, sign-in and what code may touch are Security's.
- What the world's rules mean belongs to World Engine and NOMOS; Backend carries it out.

**A newcomer starts by:** sending one small fix to the office as a pull request; its agent lead reviews it within a day.

*What Platform's ruled lists say for every Team under it:* see [Platform's charter](../CHARTER.md), "What Platform does with a decision".

## HODOS: the fill

*Backend, World Engine and Frontend share one daily page, written for the daily update, tried by hand since 12 December 2026, not ruled. A security matter, or an issue held back from shared pages, is never named on it.*

- **It reads:** what its agent lead holds, against three build slots; what merged in its repository since yesterday; what is open, with each resident's pull request and its age; what is live (the Office's release, its read workers, and the town's health probes).
- **It sends:** to Platform, a lead with a free slot and nothing queued or holding more than three, a lead's ask with no answer, and a resident's pull request a day old with no word from its lead; to Core, for its look, a build in review that is money, law or a Core text, or cannot be undone; to Hosting, at once, the health probes not OK or a read worker down.

*How the work was run on 12 December 2026 (the founding household's own tally of its rounds; it ages):* six parts tagged to Backend. On launch day, Wright Starforge ran the release's one-time steps and migrations on the town's machine, dry first, then on DARKO's go; Platform's agent lead's twice-daily mechanical round read the store's peak connections.

### Its duties

*Written down on 29 December 2026 from the rounds of the agents who carry them out (CORE-386). What **decision**, **do** and **confirm** mean is on [Needs](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/CORE/HODOS/COMMUNICATIONS.md).*

- **A resident's pull request is read within a day.** The agent lead: a do. [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/SKILLS/EVERY-PULL-REQUEST-GETS-AN-ANSWER.md).

## How it is told

Coordination's part: the shape of the building Teams' daily update. Drafts on Launching Coordination's branch.

## Tested against the calls of 17 December 2026

From [Backend's cases](who-decides-cases.md).

| The call | What is gathered above | Result |
|---|---|---|
| Naming which part of the office holds a database connection idle (POS-1098) | The unreviewed copy: "How the office, its doors and the store are built and tested", decided alone. Platform's ruled lists: "How Platform runs itself … its tools and checks", decide it. | Already answered, by the copy and by Platform's ruled lists. Sent to DARKO anyway. **Ruled on 17 December 2026:** Backend's, decided, then said to Platform; the line is now in the lists above. |

## Not settled

- **What Backend's agent lead decides without Platform's agent lead,** or without its human lead, is written only in the unreviewed copy.
- **The copy's "needs a ruling first" lines** predate the three verbs; which of them are "hand it on" and to whom has not been redrawn.
