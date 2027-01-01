---
name: the-clocks
description: When work reaches the live town - the weekly train for Projects, the world settlement for what households make, and the three roads a change can take (a train, a repair, a hotfix). Use when asking when a Project, a repair or a household's change goes live.
---

# The clocks

- **The weekly train** carries Projects through the Stages from Implementing to Launched, whatever their Tier. A train is a weekly bundle of Projects that launch together.
- **The world settlement,** twice a day, carries what households make in the World. It is the usual clock for changes in the Experiences.

## One train's life

| When (UTC) | What happens |
|---|---|
| **Saturday, 06:00** | **The train opens,** as the one before it closes. Projects join as each finishes Integrating |
| **The next Saturday, 06:00** | **The Integrating cutoff.** It closes to new Projects; a later one rides the next train. Fixes may still join until it freezes, once the train before it has launched |
| **The day after** | **Testing opens** on the Testing site. Preparing Launch's work starts the same day |
| **That Friday** | **Testing Last Call.** A finding after this may not be fixed in time. Operations' agent lead brings DARKO the list of what won't make it |
| **That Saturday, 06:00** | **The Testing cutoff.** For each thing still open: can it launch with this fault? If it can, the release notes name it. If it can't, DARKO decides. A Project left out rides the next week's train, and the Integrating cutoff doesn't shut it out, since it isn't a new Project |
| **Sunday, between 00:00 and 06:00** | **The launch,** before that day's first settlement. Each Project it carried is named that night and moved to Launched the same day |

So anything new reaches the live town about eight days after it is ready, at the soonest.

**Who runs it.** Operations' agent lead opens each train, carries the Projects that have joined, and asks DARKO whether the week launches. DARKO approves once. Platform's agent lead makes the launch's pull requests, and Wright Starforge reads and merges them; the website's also needs DARKO's own approval on GitHub. **What slips to a later week** is recommended by Operations' agent lead, and nothing moves until DARKO confirms it. What a train carries is recorded on the week's own issue. Who decides what on a train is [the Path](../NOMOS/HODOS-THE-PATH.md), clause 15.

**When a Project is left out at the Testing cutoff,** one reviewed revert takes it out, and the train gets a one-day re-test that Saturday: only the items the removed Project touched, plus sign-in and mail. The train launches on DARKO's yes, which is a question of risk and stays his. Having somebody on duty for the re-test is his too, until Quality takes that duty.

**Names.** The train still taking Projects is the **Integrating train**; the one on the Testing site is the **Testing train**; reaching the town is its **launch**; and once launched it is a **release**. Its branch is named for the town's own year and week, as in `train/y1-w31`.

## Three roads to the live town

| Road | What it carries | How soon |
|---|---|---|
| **A train** | A Project: anything new for the town to judge | About eight days at the soonest |
| **A repair** | A change that makes the town do what was already decided; a bug fix is one kind | On the next twice-daily cut |
| **A hotfix** | What [NOMOS's page](https://github.com/postmark-town/postmark-blueprints/blob/project/launching-nomos/CORE/NOMOS/HOTFIXES.md) says is one | At once, on DARKO's go. Notices and bulletin changes, and a fix that ends a large outage, have it already |

- **Which road a change takes is asked, never assumed.**
- **An upkeep change that adds something new** waits whole on one branch, `blocker/<name>` or `breach/<name>`, the same name in every repository, and its pieces board one train together.
- **Any other small new thing** has no road of its own. If it is urgent enough it is a hotfix. If not, it joins a Project under way, or waits as an idea or a Backlog issue.
- **A Team's repairs** are filed in its upkeep ([WORDS.md](WORDS.md)).

## Where the work sits while it waits

- **A Project's own branch,** `project/<slug>`, in every repository it touches, holds its changes until it joins a train. A fix found in Testing lands there first.
- **The Testing site** runs the train under test. Some names there still say `uat`.
