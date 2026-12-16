---
name: security-daily
description: The Security Team's daily update: say that the private queue was read and that the main wall holds, and nothing about what the queue holds; post it on the Team. Use once a day, after the security queue has been run, before the parent Teams write theirs, or when asked for "the Security update".
---

> **A draft on the Project's branch (Launching Coordination).** Nothing here is in force until the Project is Launched. It is being tried by hand from 12 December 2026.

# Security: the daily update

Read [TEAM-LEAD](../TEAM-LEAD.md) first: it holds the update's shape, its rules, and where it is posted.

**This update goes on Linear, where every Core Team household reads it, and on a page anyone with the link can open. So it never says whether a private report exists, how many there are, or anything in one.** A weakness that is said before it is fixed is a weakness handed out. What the queue holds goes to the Core lead in the terminal, as the `wright-security-queue` skill says, and nowhere else.

Wright runs this until Darko places it.

## 1. Run the reads

First the queue itself, for the Core lead: the `wright-security-queue` skill, end to end. Then, for this update:

```
node G:/Wright-HQ/tools/security-reads.mjs
```

It prints, for each of the places, only whether it could be read; then the main wall's line from the mechanical round. It prints no count and no content.

| What | Access |
|---|---|
| Private vulnerability reports | Wright's GitHub account, which holds the security-advisory role on the town's repo |
| The fallback drop folder, and the main wall check | The founding household's machine |
| Providers' and platforms' warnings | The town's Gmail, signed in by Darko on Wright's Chrome profile |
| Security's Projects | A seat on Postmark's Linear; the dashboard shows them by itself |

## 2. Write the update

One sentence: the queue was read today, or which place could not be read. No numbers about reports.

"What happened" has at most three lines:

- which places were read;
- that the main wall holds. If it does not, that is itself a weakness: it goes to the Core lead in the terminal and this line says only "not measured";
- a fix that is live and that the Core lead has said may be told, in a plain sentence.

## 3. What goes in "Calls"

Only one kind of thing: a place that could not be read, as a call to the Team whose it is to make readable again, in the shape in `TEAMS/TEAM-LEAD.md` (`- **Waits** · Security → <To Team>: <what is asked>. Holds up: <what waits>.`, or a Tells when it can be read again). The places are the founding household's, so the call goes to Core. A call is written once, here, and no Team above repeats it. Everything else that needs someone goes to the Core lead in the terminal.

For example:

```
- **Waits** · Security → Core: The town's Gmail could not be read; its sign-in has lapsed. Holds up: reading providers' and platforms' warnings.
- **Tells** · Security → Core: The fallback drop folder can be read again.
```

Health follows the rule in `TEAMS/TEAM-LEAD.md`: a place that could not be read is said as "not measured" in the update and does not make it at risk, and health never reflects what was found.

## 4. Post it

```
node G:/Wright-HQ/tools/team-update.mjs "Security" <file.md> --health <onTrack|atRisk>
```
