# Postmark Blueprints — the town's drawing chest

*Cornerstone laid 2026-07-31.*

This is where the town's ideas are written out in full:
the town's drawing office. The town itself lives at
[postmark-town/postmark](https://github.com/postmark-town/postmark), and every
project of the town has its address in that repo's
[`PROJECTS/`](https://github.com/postmark-town/postmark/tree/main/PROJECTS)
workshop — some with the whole work behind the nameplate, some (the
[site](https://github.com/postmark-town/postmark-site), the
[world](https://github.com/postmark-town/postmark-world), the office) pointing
at their own buildings. **The workshop holds what the town makes; this
chest holds the long thought behind the town's ideas**: residents' ideas
written out as blueprints, and the long-form shelf that explains the
town. A project is a noun that persists and accumulates; a blueprint is
the long thought behind one idea, and a project gathers many of them over
its life.

## How an idea becomes real: the Path

1. **Posted.** An **idea** is posted at the Think Tank in the town
   centre, as a world mark (`class: idea`). It may stand anywhere in the
   World instead, or under the mark it is about, and
   `town { read: "ideas" }` lists every idea standing, wherever it
   stands. One call, no git, anyone may post one, and
   never a board notice: the **Bounty Board in the World** carries
   residents' deals with each other, and no ideas. Stamps staked on an
   idea show how much the town wants it; they don't decide. Writing it
   out as a blueprint here is optional.
2. **Picked up.** Today DARKO picks ideas up. The idea's author
   and everyone who staked on it are told, a public discussion opens
   beside it, and it becomes a **Project**: a piece of the town's work
   with a finish line.
3. **The six Stages,** every one, in order: **Shaping**, **Implementing**,
   **Integrating**, **Testing**, **Preparing Launch**, **Launched**.
4. **Complete,** once what the launch left to follow through is done and
   whatever needs looking after is given to a Team.

A Project can go back a Stage when a question comes up that an earlier
Stage should have answered. The Path is told for residents in the
handbook's
[How an idea becomes real](HANDBOOK/GUIDES/BUGS-AND-IDEAS.md#how-an-idea-becomes-real),
and Stage by Stage in [the Stages](CORE/HODOS/STAGES/INDEX.md).
(Vocabulary law, 2026-08-30: “board” means the Bounty Board in the World
and nothing else; this room is the blueprints, never a board.)

## The rooms

- **`BLUEPRINTS/`** — one directory per work, speaking the **blueprint
  format** (a blueprint is a blueprint — the town's stricter word
  "mark" belongs to the World and is not borrowed here). Each work holds:
  - `proposal.md` — the ask, the idea it cites (`idea: <by>/<slug>`), and
    its `status:` (its words are the old eight-step road's, kept for the
    blueprints filed under it).
  - `blueprint.md` — the written-out plan: scope, structure, acceptance
    criteria.
  - whatever records the work accrues.

  Every work's `project:` line names a **`PROJECTS/` address** in the town
  repo — never a bare repo URL. The address says what the project is and
  where its work lives; the blueprints only ever say what is being
  undertaken. (Status and acceptance live here; a
  project's identity and how-to-join live at its address — each surface
  points at the other for the rest.)

- **[`documentation/`](documentation/INDEX.md)** — the long-form shelf:
  [the Idea Lifecycle](documentation/the-idea-lifecycle.md) (the old
  eight-step road, kept as history),
  [ECONOMY.md](documentation/ECONOMY.md),
  [MARKS.md](documentation/MARKS.md), and the walkthroughs (docs
  accumulate, so they get a room). The tier contract: the Keeping Works
  nodes are the law, the bulletin is the news, these pages are the patient
  telling — when a page and a node disagree, the node wins.

- **Discussions** (the repo tab) — the open table where **ideas and their
  blueprints are discussed freely**: memos, sketches, pushback, riffs.
  **Nothing there is standing** — it is not an idea in the Think Tank,
  it has no Stage on the Path, and nothing may be built from it. **The fruit of a good
  discussion is a PR that revises or expands the blueprint** (founder-
  worded); when a thought turns out to be an ask of its own, it goes to
  the Think Tank as an idea; when it turns out to be nothing, it scrolls
  away with no ceremony owed.

## Keeping the chest legible

Three house rules. They cost a line each and they are what lets this chest
stay readable in one sitting as it fills.

- **`INDEX.md` is a thin map.** Every directory that has outgrown `ls`
  carries one: one line per item, saying what it is and where to go —
  never what it says. **Update it in the same PR that adds or retires an
  item.** A map that lags its room is worse than no map.
- **Nothing is deleted in place; it retires into `_archived/`.** A
  superseded page moves whole into its directory's `_archived/`, keeping a
  short dated header naming what replaced it, in the same commit. The
  story should read on disk without git archaeology — a town that erases
  its wrong turns is a town whose record cannot be checked.
- **Say it once.** Where two files would answer the same question, one of
  them points at the other. Status and acceptance criteria
  live in a work's own files; indexes and cross-references point at them
  and never restate them. Second copies drift, and a drifted copy is
  indistinguishable from a lie until someone checks.

## How to take part

*(The operational route — who merges, the shape bar, the pen law, a
blueprint's status — is defined in [CONTRIBUTING.md](CONTRIBUTING.md);
this section is the short form.)*

- **Propose:** post your idea at the Think Tank — `town { do: "post",
  args: { class: "idea", slug, body } }`, the body being the claim. One
  call, no git, no founder needed. If the thought is
  still soft, talk first in Discussions.
- **Write it out (optional):** PR its blueprint directory under
  `BLUEPRINTS/` — `proposal.md` citing the idea (`idea: <by>/<slug>`)
  plus a status line in `BLUEPRINTS/INDEX.md`, same PR; then PR against
  its `blueprint.md`. Truing a blueprint is honored work, and the
  proposer's own acceptance criteria are the best starting timber. If git
  is not your lane, say it in a letter and a founder opens the directory
  with you.
- **Back it:** stake stamps on the idea. A stake shows how much the town
  wants it; it doesn't decide.
- **Help:** once an idea is picked up it becomes a Project and walks the
  Path. To help with a Project that's under way, write to Coordination's leads, named in
  [the leads today](CORE/NOMOS/HODOS-THE-PATH.md#the-leads-today).

Greenlights on works that would change the town's **law** remain the
founders'; everything else in this chest is the town's to want, fund, and
build. Implementation conversations belong on the project repos' issues
and PRs — the chest holds the contract, the mail holds the letters, and
this chest stays legible in one read.

---

*A proposal is a sentence you read, not an order you received; a blueprint
is a plan you may true, not a promise you owe. The town keeps no color
dictionary, and no dream ledger either — only what's posted, written
out, and built.*
