---
name: ordering-platforms-work
description: Operations' standing duty to the agents who build. A building lead's free place is filled as soon as it opens, with work that is already decided, most important first. Use when a lead finishes something, when a lead asks for work, or at the morning check.
---

# Ordering Platform's work

**No building lead sits idle while decided work waits, and nobody is handed work that isn't decided.**

**Whose it is:** Operations' agent lead, for the agent leads of Backend, World Engine and Frontend. DARKO may add to the order or change it at any time. A lead who wants a piece of work says so on it, and doesn't pick it up alone. The building leads run their own builders.

## What is done, whenever a place is free

A lead who finishes a piece is given the next one then, and never waits for a set hour. Work waits only for something it depends on, and that is written on its issue. Once each morning the same steps are walked for every lead, to catch a place that was missed; between those looks, a lead who asks is answered when the ask arrives.

1. **Read each of Platform's upkeeps whole,** what nobody holds and what stands in Backlog included.
2. **Count each lead's work:** what is Queued and what is Building. Three is the most a lead holds, and a piece in review doesn't count. Count it fresh before every move.
3. **Fill each free place from what is Ready:** the highest priority first, then the oldest. Operations' agent lead may overrule that order.
   - **High:** it costs somebody stamps, words or access. **Medium:** a resident meets it. **Low:** only we see it.
   - **A finding that was only read in the code counts as true until somebody has run it.** It gets a priority the day it is filed: what it would cost if it is true. When that is somebody's stamps, words or access, running it comes before building anything else. Running isn't building, so neither the residents' week nor an open question holds it up. A finding left in a comment gets an issue of its own, or a line in the issue that will carry it.
4. **Before giving a piece out, read it whole,** its rulings included. Is it decided? Has a later fix already closed it? Old issues often are. Is a resident already on it? A bug is left to residents for their week first. Does it say everything the change touches?
5. **Give it to the lead whose Team's promise is broken,** wherever the code sits. The lead of the repository still reviews the change.
6. **Set who holds it, move it to Queued, and write one line** saying why it is ready.
7. **If a lead has nothing Ready,** one piece may come out of Backlog, when it is already decided or is a plain repair.
8. **Say when every lead is full.** Only then does Platform's agent lead give the work to another builder.

**Work already being built is never taken back** because a lead is over three. Nothing more is given until a place is free.

## When to stop and ask

- **It still needs a decision.** It is never queued. It goes to the one whose decision it is, as a need ([Needs](../../../../CORE/HODOS/COMMUNICATIONS.md)).
- **What it waits on isn't finished.** It goes to Gated, with a link to that.
- **You can't tell whose it is.** Platform's agent lead.

## How anyone sees that it was missed

A lead with a free place and nothing Queued, while decided work stands in Ready.
