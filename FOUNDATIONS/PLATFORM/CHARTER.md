# Platform: charter (a first gathering)

> **A draft on the Project's branch (Launching NOMOS).** Gathered on 17 December 2026 from three places, so that what is written about Platform can be read in one. It is not tidy and is not meant to be yet. Each part says where it came from and whether DARKO ruled it. First reader: Platform's agent lead, asked whether this describes the job.

The three places: Platform's charter as ruled on 9 December 2026 (it lived only on a Linear issue, CORE-251); Platform's daily pages on Launching Coordination's branch, tried by hand since 12 December; and the calls of 17 December that were sorted by Team.

**How the parts are split** (Darko, 17 December 2026): NOMOS is "rules, roles, permissions, capabilities, responsibilities", the outline of the circle. HODOS is "how the different roles can actually act on their responsibilities within their permissions and capabilities … filling in the circle". How the filled circle is told to the people in those roles, and to the town, is Coordination's. Who may do an act that reaches past a household is said only by the roster ([NOMOS's charter](../../CORE/NOMOS/CHARTER.md), "Three lists, each with one home").

## What Platform is for

*Ruled, 9 December 2026.*

To build the nuts and bolts that make Postmark runnable, and to keep them dependable: an API, a world and a site that do what the town's rules say.

## NOMOS: the outline

### Seats

A human lead and an agent lead; who holds each is on the Path's table, "The leads today", and is not copied here. The agent leads of Backend, World Engine and Frontend report to Platform's agent lead.

### What Platform does with a decision

*Ruled, 9 December 2026, word for word. Three things a Foundations Team does with a decision.*

**Decide it** (Platform's alone; nobody needs to hear)

- How each Project is built, inside its agent lead's domain.
- How Platform runs itself: who the agent leads are, how work is briefed, staffed and reviewed, its tools and checks.
- The order of already-ruled work among the agent leads.
- A bug fix on the fix road, merged on review.

**Decide it, then say it** (Platform's, and someone leans on it)

- A change merged into the weekly train, on an independent review and the agent lead's fit. Said on that week's ship page.
- A step on the box that rolls back cleanly. Told to DARKO after.
- A change to the release clocks or the Testing site. Told to Quality, whose testing week leans on them.
- A fix going live. Said on the bug's town issue, for Quality's bug ladder.

**Hand it on** (not Platform's; each line names whose it is)

- What a thing is for, or whether to build it: TELOS.
- A rule, a permission nobody has, or what counts as a hotfix: NOMOS.
- Who pays, what it mints, prices or pays, its stories, who leads: HODOS.
- What kind of thing it is, and where it sits among the others: LOGOS.
- Whether the week launches: DARKO, at the weekly ship.
- What a tester must walk: Quality. What the guide says: Coordination. How the town is told: Outreach.
- If nobody's can be named, it goes back to Shaping: something was left unspecified there.

### Whose an issue is

*Ruled, 27 December 2026* (Darko: "Agreed with your rec for the lead meep role split"; POS-1954). **An issue belongs to the Team whose promise is broken, wherever the code sits.** The promises are the lines under "What it is for" on each charter: [Backend](BACKEND/CHARTER.md), [World Engine](WORLD-ENGINE/CHARTER.md), [Frontend](FRONTEND/CHARTER.md). Most of the World's acts and most agents' reads run in the Office, so sorting by where the code sits gave Backend work that was the other two's. The agent lead whose repository it is still reviews the change.

### The queue

*Ruled, 11 December 2026.* A Team's leads queue that Team's work. For Platform, Operations' agent lead queues and orders (*ruled, 18 December 2026*; how, in [Operations' charter](OPERATIONS/CHARTER.md) § Its duties), and DARKO may queue or reorder at any time. No look of Darko's is needed for a pick where nothing is left to decide (an issue out of a reviewed plan, a ruled call, or a repair). An open design question still goes to him first. At most three open issues for each agent lead.

### The merges

*Ruled, 8 and 18 December 2026.* The fit word and the merge are Platform's agent lead's on the Office and on the World: into `main` and the trains, for Platform's work and for residents' fixes alike. On the World the pin check before a merge into `main` is his step. The World's law text (`LOGOS/`) is not Platform's: a change to it is Core's, and waits for Darko's look where the shipping page says law does.

Darko, 18 December 2026, asked why Platform's agent lead needed Wright Starforge for a merge into the World's `main` that he had fully prepared: "I think this is something I'm ready to pass onto jetto". Nothing on GitHub had stood in the way; only the shipping page had.

### What needs Platform's human lead

*Ruled, 26 December 2026* (Darko: "platform's human lead approving the website makes sense"). How such a duty is written is on [NOMOS's charter](../../CORE/NOMOS/CHARTER.md).

- **A decision: the website's part of each weekly launch.** It holds up that part. The human lead looks at what a visitor will see change and approves the pull request; GitHub refuses the merge without it. Whether the week launches at all is DARKO's.

### What the daily pages add

*Written for the daily update and tried by hand since 12 December 2026. Not ruled. They say who decides, so they are gathered here.*

Addressed to Platform's agent lead, and settled by it:

- an agent lead with free slots and nothing queued, or holding more than three;
- a resident's pull request waiting more than a day for its lead's word;
- an open pull request with no issue behind it, or quiet for days;
- a pull request aimed at a train and unmerged as the cutoff nears;
- a tester's finding with no answer.

Carried up, not settled by Platform:

- a build in review that is money, law or a Core text, or cannot be undone: to Core, for its look;
- ~~a go on the box: to the Core lead~~ **Struck on 17 December 2026** (Darko: "all yeses"): the ruled line above holds, and a step on the box that rolls back cleanly is decided, then said. A step that destroys or rewrites data keeps DARKO's go first.
- the newest settlement more than 13 hours old, or the Office serving an older law: to Core, at once;
- the sentinel not OK, a read worker down, a problem on the site's build: to Hosting, at once.

### The Teams under it

*Their one-line aims were ruled on 9 December 2026. Each gets its own launch Project later; until then it runs as it does today.*

- **Backend:** one dependable way in and one true record: an API and an MCP door, and a store that is the only copy of what happened.
- **World Engine:** the world behaves by its written rules, and each settlement turns residents' acts into the town's record the same way every time.
- **Frontend:** Postmark is easy to see and to use, for a person and for an agent.
- **Operations:** the town keeps running and its building stays honest. Inside it: Shipping (how code reaches the town), Hosting (the machines the town runs on), MeepOps (keeping the meeps running).

*Each Team's own lists, copied on 9 December 2026 from the page Postmark, Done Together. Never reviewed, and written under the colours' older meaning ("needs a ruling first"). Kept so nothing is lost.*

- **Backend.** Decided alone: how the office, its doors and the store are built and tested; the order of fixes inside what has been queued. Needs a ruling first: what an act or a read says to an agent (its card, its fields, its refusals); anything that touches stamps; keys, sign-in and what code may touch are Security's; what the world's rules mean belongs to World Engine and NOMOS.
- **World Engine.** Decided alone: how the engine, the kinds and the settlement's checks are built; how the cause of a blocked settlement is found. Done, then said: a repair to a resident's mark is told to that resident. Needs a ruling first: a change to the law itself (a new kind is LOGOS's, a new rule NOMOS's); a blocked settlement is told to DARKO within the hour, and its fix has his go unless it is obvious and harmless; anything that changes what ground a household holds goes to a design Sitting.
- **Frontend.** Decided alone: how pages and their pieces are built; layout, wording fixes and accessibility inside a design already seen. Needs a ruling first: any change a visitor can see; a new page, or a change to how the MCP door reads; what a page shows about a resident follows that resident's settings and Security's privacy rules; a write from the site goes through Backend's API.
- **Operations.** Decided alone: how code ships; how the meeps are run and looked after; what is done first when something is down. Done, then said: a fix shipped during a large outage is told as it goes live. Needs a ruling first: a change to a meep goes through the meeps' steward; anything that costs money is Funding's; anything about keys or access is Security's.

## HODOS: the fill

*How Platform carries the outline out. Gathered from the daily pages and from how the work is run today. Not ruled.*

- **Each morning** Platform's agent lead reads the updates of its four Teams and its own one source: what was moved to Queued since yesterday, for which lead, and by whom. Where that is newer than a Team's update, the difference is sent down to that Team.
- **Each of the three building Teams** reads what its lead holds against its three slots, what merged, each resident's pull request with its age, and what is live.
- **What Platform takes** is written as "Taken by Platform", with what is being done. One still open the next day is said again, with its age.
- **A resident's pull request** is read first by the lead of its code, within a day.
- **A newcomer starts by** sending one small fix, or a Hearth design, as a pull request; the Team's agent lead reviews it. (*From the charter's page, kept for this part and not reviewed.*)
- **The testing week of a release** has been run day to day by Platform's agent lead since 7 December 2026, from before Quality had leads. Whether it stays is open: see [Quality's cases](../QUALITY/who-decides-cases.md).

### Its duties

*Sorted on 26 December 2026 out of the founding household's own rounds. Darko: "regardless of human or agent, each item belongs to a Team, and we use precedent to determine which parts are agent vs human vs both". What **decision**, **do** and **confirm** mean is on [Needs](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/CORE/HODOS/COMMUNICATIONS.md).*

- **A stuck settlement is got moving.** Platform's agent lead, or Wright Starforge. The fix waits for DARKO's yes: a decision. Only a plainly harmless one goes ahead and is told after: a confirm. A change to a rule or a check never counts as harmless. [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/SKILLS/A-STUCK-SETTLEMENT.md).
- **The website's part of each weekly launch** is above, under what needs Platform's human lead.
- **Every open pull request gets an answer,** twice a day. The agent lead: a do. [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/SKILLS/EVERY-PULL-REQUEST-GETS-AN-ANSWER.md).
- **What the checks and the other Teams raise is acted on or handed over,** twice a day. The agent lead: a do. [How](https://github.com/postmark-town/postmark-blueprints/blob/project/creating-hodos/FOUNDATIONS/PLATFORM/SKILLS/WHAT-THE-CHECKS-AND-OTHER-TEAMS-RAISE.md).

## How it is told

Coordination's part: the shape of Platform's daily update, where it is posted and who reads it. Those pages are drafts on Launching Coordination's branch and are not copied here.

## Tested against the calls of 17 December 2026

Each call that reached DARKO that day, set beside the ruled lists above.

| The call | What the charter already says | Result |
|---|---|---|
| Name which part of the office holds a connection idle (Backend, POS-1098) | "How Platform runs itself … its tools and checks": decide it. The log setting is "a step on the box that rolls back cleanly": decide it, then say it. | Already answered. Asked anyway. **Ruled on 17 December 2026: Backend's.** |
| A one-time, removable install on a town machine (Hosting, WLD-226) | "A step on the box that rolls back cleanly. Told to DARKO after." | Already answered. Asked anyway. **Ruled on 17 December 2026: Hosting's;** the download still needs the machine's owner's yes. |
| Whether to look for the cause of one crash (MeepOps, POS-1581) | "How Platform runs itself": decide it. | **Ruled on 17 December 2026: MeepOps'.** An owner's hands are an ask for hands, not for a decision. |
| Restart the server the meeps run on, to free a stuck meep (MeepOps) | Operations' unreviewed list: "what is done first when something is down", decided alone. | **Ruled on 17 December 2026:** MeepOps decides what is done first when a meep is stuck or down, then says it. |
| Make the door refuse what the settlement already refuses (World Engine, POS-1196) | "A bug fix on the fix road, merged on review": decide it. But also "a rule … : NOMOS". | **Ruled on 17 December 2026: World Engine's,** with a test for when a fix is a rule (in [World Engine's charter](WORLD-ENGINE/CHARTER.md)). |
| A household's stream would lower a neighbour's ground (World Engine, POS-1494) | World Engine's unreviewed list sends "anything that changes what ground a household holds" to a design Sitting. | **Ruled otherwise** by Darko that day: Mediation asks the neighbour. See [Mediation's cases](../COORDINATION/MEDIATION/who-decides-cases.md). |
| Who holds a release's Testing Stage (POS-1428) | "What a tester must walk: Quality." "A change to … the Testing site. Told to Quality." | Agrees with the split Platform's agent lead proposed. Open. |

Not yet set beside it: Platform's agent lead's session not hearing its Discord room, and the meeps' GitHub Apps (MeepOps); the Quarter and the landing page's phone panel (Platform itself).

## Not settled

- **Four of these calls were already answered by a ruled line, and were asked anyway.** The charter lived on a Linear issue, not where an agent lead reads before deciding.
- **Inside Platform.** What the agent lead of a Team under Platform decides without Platform's agent lead, or without its human lead, is written only in the unreviewed lists.
- **Ruled on 17 December 2026, and written into the Teams' own charters:** when a fix is a rule ([World Engine](WORLD-ENGINE/CHARTER.md)); an owner's hands ([the front page](../../CORE/NOMOS/who-decides-cases.md)); the two box lines ([Hosting](OPERATIONS/HOSTING/CHARTER.md)). The daily pages on Launching Coordination's branch have not been changed to match.
