---
name: what-the-checks-and-other-teams-raise
description: Twice a day a set of automatic checks reads the town's machinery, and the other Teams' updates say what they need from Platform. Every line that needs somebody is acted on or handed to its Team the same round. Use at the morning and evening round, or when the checks have not run.
---

# What the checks and the other Teams raise

**A check that finds something is only useful if somebody acts on it.** The checks cover, among other things, the settlements, the releases, the town's machines and the meeps.

**Whose it is:** Platform's agent lead, morning and evening, for every line that is Platform's or one of its Teams'. Every other line goes to its own Team the same round. An alarm about a meep goes to MeepOps' agent lead first.

## What is done, each round

1. **Did the checks run?** If the result is missing or more than two hours old, say so and have the checks read by hand. An old result is never read as today's. Read the machines' own readings too: how full, how busy.
2. **Read each line that needs somebody.** Look at the thing itself before acting: a check can be wrong, and the live reading wins over the check.
3. **Act on it, or hand it to the Team it belongs to,** the same round. A line that is expected, because something is switched off on purpose, is said to be expected.
4. **If the same line comes back,** fix what causes it. If the check is wrong, fix the check.
5. **Read what the other Teams' updates of the day ask of Platform and its Teams.** Something a Team waits on is answered on the issue it is about. Something a Team only tells us is read, and acted on if it changes anything.
6. **In the evening, read how long the slowest tests take.** A file that takes more than about two minutes is given a time limit of its own, about three times what it takes, before it stops somebody's work.

## What it hands on

- One short record of the round: what was found, what was done, and what went to whom.

## When to stop and ask

- **A settlement is stuck:** [its own page](A-STUCK-SETTLEMENT.md), at once.
- **The town is down, or a resident is stuck:** [an alarm from the town's machines](../OPERATIONS/HOSTING/SKILLS/AN-ALARM-FROM-THE-TOWNS-MACHINES.md), at once.
- **It is about keys, access or somebody's private information.** Security, in private.

## How anyone sees that it was missed

The same line stands in two rounds with nothing written about it, or a day passes with no record of a round.
