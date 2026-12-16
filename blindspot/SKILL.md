---
name: blindspot
description: Learn how your reviewers think and use it before they see your work. Debrief, after a review of a PR, SQL query, plan, design or approach (or after an incident), turns each point the user missed into a reusable lens - the signal that should have triggered it, why it mattered more than other concerns, and why the user missed it. Preflight, before a review, checks the work against those lenses and hunts for unknown unknowns. Use whenever the user shares review feedback or criticism they received and wants to learn from it, says a reviewer, lead or manager caught something they missed, asks what a reviewer would ask about their work, wants to stress-test work before sending it for review, or mentions blind spots or unknown unknowns.
---

# blindspot

A reviewer who keeps catching what you missed isn't having a new insight each time. They look through a small set of recurring angles (lenses), and they know which signals in a piece of work call for which lens. This skill rebuilds those lenses from real reviews and uses them before the next review.

Two stages share one library of lenses and the ideas behind them:

- **Debrief**, after a review: read [debrief.md](debrief.md).
- **Preflight**, before a review: read [preflight.md](preflight.md).

Pick the stage from the request: feedback already received → debrief; work not yet reviewed → preflight. If it could be either, ask.

Work is anything the user produces as an engineer: a PR, a SQL query, a plan, a design, a proposed approach to a problem. A reviewer is a person, or reality itself: an incident, a failed deploy, a query that fell over in production.

## Data

Everything lives in `data/` under this skill's base directory and is committed with the skill:

- `data/lenses.md`: the lens library
- `data/ideas.md`: the ideas behind the lenses
- `data/reviews/<YYYY-MM-DD>-<slug>.md`: one record per debriefed review
- `data/preflights/<YYYY-MM-DD>-<slug>.md`: one record per preflight

Use today's date and a short kebab-case slug naming the work.

## Lenses

A lens is an angle a reviewer looks from. Each entry in `data/lenses.md` has this shape:

    ## <Name: a short noun phrase>
    - Asks: <the question, phrased so it applies to any kind of work>
    - Fires when: <concrete signals in a piece of work that call for it>
    - Why it ranks: <what goes wrong if it's ignored, and why that outranks other concerns>
    - Why I miss it: <miss type, and the mechanism behind it>
    - Seen:
      - <YYYY-MM-DD>, <source>, <work> → <record path>

`Fires when` and `Why it ranks` carry the value. A list of lens names is a generic checklist anyone could write. What a good reviewer has on top of it is knowing which lens this particular work calls for (the signal) and how much it matters here (the ranking). Keep both concrete, and sharpen them on every sighting.

Make a lens general enough to fire on different kinds of work (the same "existing data" lens covers a migration PR, a backfill query and a rollout plan) but specific enough that its signals can be spotted. Update an existing lens rather than adding a near-duplicate.

`Seen` sources: the reviewer's name, `incident`, `self` (caught by the user in preflight), or `ai` (suggested in preflight and confirmed real). A lens seen only from `ai` is unconfirmed.

## Ideas

A lens catches the same surface next time: its signals are concrete, so it fires on work that looks like the work it came from. An idea catches the same structure in work that looks nothing like it. It is what was true in a review that stays true with the domain removed (the engine, the language, the table names), and it usually sits under several lenses. Each entry in `data/ideas.md` has this shape:

    ## <Name: a short claim>
    - In short: <the principle in a sentence or two, without domain words>
    - Recognize it by: <the shape of the situation, or of the user's own reasoning, that signals it, in any domain>
    - Looked like:
      - <how it showed up in a review> → <record path>
    - Could look like: <other places it would show up; unconfirmed until a review shows one>
    - Lenses: <lens names>

`Recognize it by` carries the value here. Test it this way: could someone who never saw the review spot the idea in an unrelated piece of work from that line alone?

## Miss types

Why the user missed a point. Each type calls for a different fix, so getting it right matters more than any other field:

- `unknown`: didn't know this could matter. Fix: learn the mechanism.
- `untriggered`: knows the concern, but nothing in this work brought it to mind. Fix: a sharper `Fires when`.
- `underweighted`: thought of it and judged it minor; the reviewer's cost model differs from the user's. Fix: understand `Why it ranks`.
- `slipped`: knew it applied and meant to check, but the check didn't happen or went wrong. Fix: process, not knowledge.

Only the user knows which one it was. Propose one, and let them correct it.

When a point fits none of these types, or none of the triage categories in debrief.md, file it under the closest one and describe the misfit in the record's `Fit notes`. Don't propose a new type or category from a single case: new ones are added only when several records show the same misfit.
