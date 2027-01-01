---
name: an-issues-state-says-what-is-true
description: HODOS's duty of keeping each issue's state on Linear equal to what has really happened to the work. An issue moves when its work goes live, and one whose state has stopped being true is caught and corrected. Use twice a day, after a release goes live, and after the World's settlement.
---

# An issue's state says what is true

**Anyone who reads an issue's state should be able to believe it.** Most moves happen by themselves, when a pull request opens or merges. This duty is what is left: the moves nothing makes, and the states that have gone stale. What each state means is on [Checking Linear](../CHECKING-LINEAR.md) § What the states mean.

**Whose it is:** HODOS's agent lead. **Today:** Wright Starforge does it, standing in.

**What it is not.** Who holds an issue, and whether they know, is the keeper's ([Keeping Linear true](KEEPING-LINEAR-TRUE.md)). A Project's Stage is never moved from here.

## What is done

**Twice a day,** each issue that says it is being built, reviewed, shipped or waiting is read against the work itself: its pull requests, what is live on the site, and which settlement the World is on.

| What is found | What is done |
|---|---|
| **The work is in the weekly release, and the release is live** | The issue moves to Shipped |
| **The work is the World's, and the settlement that holds it is live** | Shipped. A World change goes live at its settlement, never when it is merged, and never with the site's release |
| **The work went out as a hotfix, and it is live** | Hotfixed, so it never reads as part of a release |
| **All the work is live, and none of it went by those roads** | Read the issue whole: Done if nothing is left, otherwise say what is |
| **Part of the work is live** | It stays where its slowest piece is. A step someone must do by hand counts as a piece |
| **It says Building, and the work has stopped** | It goes back to Ready, or to Gated with what it waits on. **Asking its holder is not done from here:** that is the keeper's, so nobody is asked twice ([Keeping Linear true](KEEPING-LINEAR-TRUE.md) § Following up a stale turn) |
| **It says In Review, and its pull request has merged** | Move it to where the merged work now is |
| **It says Gated, and what it waited for has happened** | Whoever set the gate lifts it; they are told the same day |
| **It waits on another issue and does not say Gated** | Gated, linked to the issue it waits on |
| **It needs a decision, and the decision has been given** | The answer goes into its Rulings. Passing it to whoever acts next is the keeper's ([Keeping Linear true](KEEPING-LINEAR-TRUE.md) § Every turn has a holder) |

A release's own issues are moved after the launch, and checked again when the week closes ([Closing the week on Linear](CLOSING-THE-WEEK-ON-LINEAR.md)).

**An issue that waits says what it really waits for.** If that is a release, it names the release ("when week N ships"), never a guessed day. A date is written only when the date is real: a promise, an event, a fixed clock.

## The rules

- **A state moves only on proof:** something that could have shown the opposite. An issue that says it is finished is not proof, and neither is a comment.
- **Each move leaves one line on the issue** saying what was read.
- **When it is unclear, the lower state wins.** The board may say less than what is done, never more.
- **Nothing here settles a question.** An issue that needs a decision leaves that state only once the decision is written down.

## When to stop and ask

- **Two readings of what is live disagree.** Say so on the issue and leave its state alone.
- **The issue's words no longer describe the work.** The state is not the problem: its holder brings the description up to date first.
- **It belongs to another household's Project.** Say what you found in a comment; the Project's lead moves it.

## How anyone sees that it was missed

An issue that says Shipped for something a household cannot find in the town, or one that says On the Train after that train has launched.
