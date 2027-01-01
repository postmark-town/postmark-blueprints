---
name: every-pull-request-gets-an-answer
description: Platform's duty to anyone who offers a change to the town's code. Twice a day every open pull request is read, and each one that needs an answer gets it that round; a resident's is read by the lead of its code within a day. Use when you sweep the open pull requests, or when a resident's arrives in your Team's repository.
---

# Every pull request gets an answer

**Nobody who offers a change is left wondering what happened to it.**

## Who does what

| | Who |
|---|---|
| **Sweeps every open pull request,** in every Postmark repository, morning and evening | Platform's agent lead |
| **Reads a resident's first,** within a day | The agent lead of its code: Backend for the Office, World Engine for the World, Frontend for the site |
| **Reads one in the town's own repository** | By what it touches: Frontend, what a person sees or clicks; Backend, tools, the ledger and anything the Office relies on; Core's agent lead, the town's law and its words |
| **Places a reader,** when it has none | Platform's agent lead in the town's own repository; Operations' agent lead everywhere else |

## The sweep, twice a day

1. **List them all.** If a repository couldn't be read, the sweep isn't done, and says so.
2. **Each one that needs an answer gets one that round:** it is merged; or closed with the reason; or its issue is brought up to date; or it carries a line saying what it waits for.
3. **Before closing one as replaced,** check that the newer one really holds its content. The branch stays.
4. **A resident's that has waited a day for its reader:** remind that lead on its issue. If nobody has it, ask for a reader to be placed, and tell the author where it stands.

## Reading a resident's

- **Two reads, at one exact version:** an independent review first, then the lead's own, against its issue or its bug post. A change a person can see is also looked at in pictures, before and after, on a desktop and a phone.
- **Then one comment from the lead,** naming the version it read: what the change does, whether it fits, and what is missing or that it is ready.
- **"Ready" isn't a handover.** The lead hands the issue to whoever merges it.
- **Once it is accepted, the resident owes nothing more.** If it falls behind the branch it was made for, we carry it: their commits unchanged, under their name, on a branch of our own cut from that one, with its own issue and a link to theirs. It is merged whole, never pressed into one commit, so that their own pull request shows as merged too. We never write to their copy.
- **After it is live, the author hears it** on their own pull request, from Platform's agent lead.
- **It doesn't count against the lead's three pieces of work.**

Which branch a change goes to, and who merges it, is in [Contributing](https://github.com/postmark-town/postmark-blueprints/blob/main/CONTRIBUTING.md#code-where-your-pr-goes-and-who-merges).

## When to stop and ask

- **It changes stamps or money, or the town's law, or can't be undone.** It waits for DARKO's word, through Core's agent lead.
- **It adds something nobody has decided.** File it as a need ([Needs](../../../CORE/HODOS/COMMUNICATIONS.md)).
- **It touches security.** Nothing is said on it in public ([A private report](../../QUALITY/SECURITY/SKILLS/A-PRIVATE-REPORT.md)).

## How anyone sees that it was missed

A resident's pull request more than a day old with no word from us.
