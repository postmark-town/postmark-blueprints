---
name: launching-a-release
description: How a weekly release goes live, who calls each step, what is watched in the first hour, and how the next release is then closed and put on the Testing site. Use on launch day, after DARKO's yes.
---

# Launching a release

**A release goes live one step at a time, and no step starts until the one before it has been seen to work.** What is prepared beforehand is [Before a launch](BEFORE-A-LAUNCH.md). The hours are on [the clocks](../../../../../CORE/HODOS/CLOCKS.md).

## Who does what

| | Who |
|---|---|
| **Says the week launches:** a decision, given once | DARKO |
| **Calls each step, reads the result, and keeps the log** | Operations' agent lead |
| **Makes the pull requests,** and does every step on the town's machines | Platform's agent lead |
| **Merges them all on launch day,** the release into the main branches | Core's agent lead |
| **Merges the World's part into a release that is still being made** | Platform's agent lead |
| **Approves the website's part:** a decision | Platform's human lead |

The first launch Operations' agent lead runs is the one of 10 January 2027. Until then Platform's agent lead runs it.

**Any of the agent leads can call a stop.** Nobody argues it until it has been looked at.

## What is done, in order

1. **Write down the way back before anything goes live:** which version to return to, how, and from which step on it no longer works. Going back once the World's part is in has never been tried.
2. **Wait for the last settlement to finish.** From then until the World's part is in, nothing else is added to the World.
3. **The Office goes live, and the town's own code right behind it.** Try both. Two of the agent leads say it is good before the next step. A town file the Office keeps a copy of changes in the same release as the Office. Some releases need the two at the same moment and not one behind the other; that release's own steps say so.
4. **Then the World, then the website.** Then the release notes and the handbook's changes are published.
5. **Check that everything the town's machines run is what this release says.** What differs is put right, or named on an issue, the same day.
6. **Watch the first hour:** errors, refusals, slowness. The counts go in the log. This is done by hand: no tool says how many errors are too many.
7. **Tell the agent lead of each Project it carried** that it is live.
8. **The launch is finished when the next settlement has gone through,** and somebody has read it.

## Then the next release

Operations' agent lead calls the freeze once the launch is through, and holds the release on the Testing site and its repairs. The steps on the town's machines are Platform's agent lead's.

- **It freezes:** from now on it takes only fixes for what testing finds, and whatever goes live in the meantime.
- **It is put on the Testing site,** and somebody looks that it is really there before testers are told ([Running a testing week](../../../../QUALITY/FEEDBACK/SKILLS/RUNNING-A-TESTING-WEEK.md)).
- **Every release still being made takes in what launched,** the same day.

## When to stop and ask

- **Something breaks.** Go back first, while the way back still works. After that, DARKO is told at once, and it is fixed as a hotfix.
- **A step changes stored records, or can't be undone.** It is tried without writing anything first, and it needs DARKO's yes for that step.
- **Something new turns up that would have changed his yes.** The launch stops, and he is told.

## How anyone sees that it was missed

The release's issue has a step with no result beside it.
