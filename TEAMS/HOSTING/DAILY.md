---
name: hosting-daily
description: The Hosting Team's daily update: is the town up, what alarmed on the box, and are the test sites reachable; written in the Team update's shape and posted on the Team. Use once a day, before Operations writes its own, or when asked for "the Hosting update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Hosting: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted. This page says what Hosting reads and what it sends upward.

Hosting is the box the town runs on, its domains, and the test sites. Wright runs this update until Darko places it.

**The town down is TOP PRIORITY. It is said and worked the moment it is seen, never held for this update.**

## 1. Run the reads

```
node G:/Wright-HQ/tools/hosting-reads.mjs
```

It prints: the sentinel's verdict and any probe that is not green; how long the Office has been up, and its read workers; whether the Testing site answers; the mechanical round's box checks (the roll-call of services with each alarm, certificates, stale servers, CPU, the traffic snapshot). A read that failed prints `NOT MEASURED`.

| What needs more than a public read | Access |
|---|---|
| The box's roll-call and the other box checks | The founding household's machine, and through it a login to the box |
| The Testing site's and dev's own health | Membership of the testers' GitHub team, or the founding household's machine that hosts them |
| Units and migrations that differ between the repo and the box | A login to the box; read at each launch |

For each alarm, read why before writing it down: an alarm with a known cause is told with its cause, in plain words.

## 2. Write the update

One sentence: is the town up, and is anything alarming. Then up to four numbers: probes green; read workers ready; hours since the Office last started; alarms on the roll-call.

Then "What happened", three to five lines: the town's health; each alarm and its cause; a restart, and whether it was meant; anything that changed on the box.

Nothing here names a weakness that is not yet closed (an expired certificate, an open port): that goes to the Core lead in the terminal, and the line says "not measured".

## 3. What goes in "Calls"

Every line under `### Calls` is a call from Hosting to one Team: `- **Waits** · Hosting → <To Team>: <what is asked>. Holds up: <what waits>.` or `- **Tells** · Hosting → <To Team>: <what was done or found>.` The To Team is a Team, never a person or an agent; what is the Core lead's to decide goes to Core. A call is written once, here, and no Team above repeats it. A decision already in Darko's picker is not written as a call. The shape and its rules are `TEAMS/TEAM-LEAD.md`.

| What the reads show | Mark | To |
|---|---|---|
| An alarm with no known cause | Waits | Operations, that day |
| A service the box runs that the repo does not list | Waits | Operations, which adds it or names the issue that will |
| A certificate within three weeks of expiry | Waits | Operations |
| A test site that cannot be read or reached | Waits | Operations |
| A step on the box that destroys or rewrites data | Waits | Core, whose go comes before it is run |

For example:

```
- **Waits** · Hosting → Operations: The Testing site's health could not be read from outside the testers' sign-in. Holds up: reading the Testing site.
- **Tells** · Hosting → Operations: The site's certificate was renewed today, good to March.
```

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Hosting" <file.md> --health <onTrack|atRisk|offTrack>
```
