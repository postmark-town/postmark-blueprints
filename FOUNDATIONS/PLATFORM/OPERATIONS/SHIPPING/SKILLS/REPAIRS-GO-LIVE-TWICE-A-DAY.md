---
name: repairs-go-live-twice-a-day
description: A repair doesn't wait for the weekly release. Twice a day, whatever repairs have been merged and passed go live, are checked in the live town, and are carried into the releases still being made. Also says how a hotfix goes out. Use at the morning and evening round, or when a hotfix has its yes.
---

# Repairs go live twice a day

**A repair makes the town do what was already decided, and adds nothing new.** It goes live the same day or the next, without asking DARKO each time. Anything a person or an agent could newly see or do rides the weekly release instead, however small it is.

**Whose it is:** Platform's agent lead, morning and evening, for the Office and the site, until the release of 10 January 2027 is live. From then on it is Operations' agent lead's, with the steps on the town's machines still Platform's. The World needs none of this: its repairs go live at the next settlement. **The town's own code** needs no release either: it is live once it is merged and the site or the server has fetched it, so it is looked at in the live town. A town file the Office keeps a copy of is the exception: it needs an Office release as well.

## What is done, each round

1. **Has anything been merged since the last one went live?** If not, say so. That is the usual answer.
2. **Did the full tests pass on exactly what would go live?** If they didn't, it waits, and the round says what is wrong.
3. **Keep clear of the settlements,** at 06:00 and 18:00 UTC: nothing goes live in the hour before one or the hour after. On the Office, the hour of each mail crossing (00:00 and 12:00 UTC) is kept clear too. **Look at what residents are doing, too:** an event in the town can make a restart wait.
4. **Send it live, then look at the live town.** The town itself says which version it is running. A finished job on GitHub isn't proof.
5. **Say on each bug's public issue that its fix is live,** so the Bug Catcher can record it. The issue closes then, and not when the code was merged.
6. **Carry it into every release still being made, the same day,** the one in testing included. Otherwise the next launch would undo the repair.

## A hotfix

**Whether something is a hotfix is never Platform's to say** ([What counts as a hotfix](https://github.com/postmark-town/postmark-blueprints/blob/project/launching-nomos/CORE/NOMOS/HOTFIXES.md)). Once it has DARKO's yes, which that page says two kinds already have:

- It is built, reviewed and tested like anything else. It skips only the testing week.
- What was not measured is said before it goes, not after.
- Once it has its yes and an independent review, it is merged: by Platform's agent lead in the Office and the World, by Core's agent lead on the site and in the town. Then steps 4 to 6 are the same.

## When to stop and ask

- **A repair turns out to add something.** It moves to the weekly release. Nobody needs to be asked.
- **It changes stamps or money.** DARKO's word comes first.
- **What went live broke something.** Go back to the version before it first, and find out why afterwards. Tell Core's agent lead at once.

## How anyone sees that it was missed

A repair that was merged and passed, and isn't live more than twelve hours later.
